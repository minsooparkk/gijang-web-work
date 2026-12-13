---
name: "nhis-edi-login"
description: "국민건강보험공단 EDI(edi.nhis.or.kr) 사업장 공동인증서(하드디스크/이동식) 로그인과 로그인 실패 진단. AnySign4PC 인증서 입력창 열기(키보드보안 확인 멈춤 우회 포함), 인증서 선택, 비밀번호 관리자 항목으로 비밀번호 입력, 로그인 성공 확인. '건강보험 EDI 로그인', '건보 EDI 로그인', '공단 EDI 인증서 로그인이 안 돼' 요청과 자격취득·상실 신고, 고지내역 조회 등 건강보험 EDI 작업 전 로그인이 필요할 때 사용. 국민연금 EDI, 근로복지공단, 브라우저 인증서(AnySign Lite) 로그인 제외."
---

# 국민건강보험 EDI 사업장 공동인증서 로그인

## 범위와 안전 수칙

- 스킬 범위는 로그인까지. 신고·발급·수임 처리는 사용자가 요청한 경우에만 진행
- NPKI 폴더는 존재 여부와 폴더명만 확인. `signPri.key`, `.pfx` 파일 열람·복사·업로드 금지
- 비밀번호 값은 읽지 않음(`inputValue`, `evaluate`로 확인 금지). 채워졌는지는 새 스냅샷으로만 확인
- 로그와 결과 보고에 사업장관리번호·사업자등록번호 전체, 인증서 일련번호, 비밀번호 미기재. 인증서는 용도와 만료일로 지칭

## 0. 현재 상태 확인

- `https://edi.nhis.or.kr/homeapp/wep/m/retrieveMain.xx` 열기
- 메인을 열 때마다 공지 팝업 창(`retrievePopupData.do`)이 1~2개 열림. 내용만 확인하고 닫음
- 상단에 `로그아웃` 링크가 있으면 이미 로그인된 상태이므로 종료
- 브라우저 권한 확인. 둘 중 하나라도 `granted`가 아니면 README의 브라우저 설정을 사용자에게 전달하고 중단

```js
const perm = await page.evaluate(async () => {
  const o = {};
  for (const n of ['loopback-network', 'local-network-access']) {
    try { o[n] = (await navigator.permissions.query({ name: n })).state; } catch { o[n] = 'unsupported'; }
  }
  return o;
});
console.log(perm);
```

## 1. 인증서 입력창 열기

- 메인 로그인 영역에 `공동인증서 로그인` 이미지 링크가 두 개 있음
  - 첫 번째 `enableAnySignLite(false)`: 하드디스크 인증서, PC 보안 프로그램(AnySign4PC) 사용. 이 경로 사용
  - 두 번째 `enableAnySignLite(true)`: 브라우저에 저장한 인증서(AnySign Lite). 쓰지 않음
- 링크를 누르면 먼저 키보드보안(TouchEn nxKey) 설치 확인을 거침. 이 확인이 응답 없이 멈추거나, 확인 창이 자동으로 넘어가 페이지가 새로고침되기만 하는 경우가 많음
- **항상 아래 직접 호출로 입력창을 열 것.** 링크로 열면 사이트가 `키보드보안 프로그램 선택 설치` 체크박스를 켜고 `mTouchEnnxKeyEnable = true`로 창을 띄우는 경우가 있음. 이 상태에서는 자동완성 제안으로 암호를 채워도 칸이 비어 있고 `확인` 버튼이 비활성화됨(실측). 링크로 이미 창이 열렸으면 `#xwup_CancelButton`으로 닫고 직접 호출로 다시 열기

```js
await page.evaluate(() => {
  AnySign.mTransKeyEnable = false;      // 가상키보드 끔: 일반 암호 입력칸 사용
  AnySign.mTouchEnnxKeyEnable = false;  // 키보드보안 끔
  AnySign.mAnySignLiteEnable = false;   // 하드디스크 인증서(AnySign4PC)
  Sign_with_option(0, '', callbackAnySign);
});
```

- `mTransKeyEnable = true`이면 암호칸이 가상키보드 전용(`data-tk-kbdtype`)이 되어 비밀번호 관리자 입력이 먹지 않음. 반드시 `false`
- 입력창은 iframe이 아니라 메인 문서 안의 대화상자. 제목 `인증서 입력 (전자서명)`
- 로딩 이미지(`#AnySign4PCLoadingImg`)만 계속 보이면 PC 보안 프로그램과 통신이 막힌 상태. 5단계 표 참고

## 2. 인증서 고르기

- 인증서 위치는 기본값 `하드디스크` 유지
- 목록 열: 구분 / 사용자 / 만료일 / 발급자
- 사업장 명의로 발급되고 건강보험 EDI에 등록된 인증서 선택. 우선순위: 사용자가 지정한 인증서 > `범용기업` > 그 밖의 기업 인증서
- **주의:** 창이 열릴 때마다 목록 첫 행이 자동 선택됨. 첫 행이 은행 전용 인증서(`은행기업`)인 경우가 많으므로 매번 원하는 행을 직접 클릭
- 선택 확인은 `aria-selected`로 함. 이 창은 접근성 트리의 `[selected]` 표시도 실제 선택과 일치함
- 대화상자가 두 겹(dialog 안의 dialog)이라 `getByRole('dialog').getByRole('row')` 체인은 실패할 수 있음. 스냅샷의 행 ref를 쓰거나 아래처럼 문서 전체에서 찾음

```js
const USAGE = '범용기업';  // 구분 열 문구
const row = page.locator('[role=row]').filter({ hasText: USAGE });
const n = await row.count();
if (n !== 1) throw new Error(`인증서 행 ${n}건: 만료일·발급자로 구분`);
await row.click();
const picked = await page.evaluate(() =>
  [...document.querySelectorAll('[aria-selected=true]')].map(r => r.innerText.replace(/\s+/g, ' ')));
console.log(picked); // 한 건, 고른 구분과 일치해야 함
```

## 3. 비밀번호 입력 (인라인 자동완성 제안으로만)

**금지:** 인증서 암호 칸에 `passwordManager.fillItemField` 사용 금지. `locator.fill`/`type`으로 직접 입력하는 것도 금지. 홈택스에서 같은 방식으로 인증서 선택창이 `확인` 전에 닫히고 서명 요청이 나가지 않은 사례 있음(2회 연속)

**사용 방법:** 인증서 암호 칸을 클릭해 Aside Vault 인라인 제안을 띄우고, 제안 목록에서 이 사이트(건강보험 EDI)용 인증서 비밀번호 항목 버튼을 클릭. 다른 사이트 항목(예: 홈택스 인증서 로그인)은 고르지 않음

- **탭을 앞으로 가져온 뒤 진행:** 백그라운드 탭에서는 칸을 클릭해도 자동완성 제안이 뜨지 않음(국민연금 EDI에서 확인). 칸 클릭 전에 `await page.bringToFront()`

```js
await page.locator('<최신 스냅샷의 인증서 암호 칸 ref>').click();
const s = await snapshot(page, { interactive: true });
console.log(s.diff);
// iframe [origin="Aside Vault"] > dialog "Aside 인라인 제안" 안에서 건강보험 EDI 인증서 항목 버튼 ref를 찾아 클릭
await page.locator('<건강보험 EDI 인증서 항목 제안 버튼 ref>').click();
const s2 = await snapshot(page, { interactive: true });
console.log(s2.diff); // 제안창만 사라지고 인증서 입력창(확인 버튼)은 남아 있어야 함
```

- 제안 클릭 후 인증서 입력창이 남아 있으면 바로 4단계. 닫혔으면 1단계부터 다시
- 제안 목록이 안 뜨면 칸을 한 번 더 클릭. 그래도 없거나 건강보험 EDI 항목이 목록에 없으면 `fillItemField`로 우회하지 말고, README대로 `https://edi.nhis.or.kr` 주소가 든 항목을 만들어 달라고 요청하거나 `handOff(page, { reason })`로 넘김. 사용자가 응답할 수 없는 실행이면 중단하고 사유 보고
- 제안 목록에는 현재 사이트 주소가 저장된 항목만 뜸. 항목 제목이 `New Login`처럼 사이트명이 없을 수 있으므로, 목록에 다른 사이트 항목(예: 홈택스 인증서 로그인)이 섞여 있으면 고르지 않고 이 사이트 주소가 저장된 항목을 고름
- 자동완성 제안을 닫으려고 `Escape` 누르기 금지(인증서 입력창까지 닫힐 수 있음)
- 비밀번호는 채팅으로 묻지 않음

## 4. 확인 클릭과 성공 확인

- 인증서 입력창의 `확인` 클릭
- 정상 흐름: `POST /homeapp/wep/login/businessSignLogin.xx` → 메인(`retrieveMain.xx`)으로 다시 이동
- 성공 기준: 상단 `사업장 회원가입` 링크 자리에 `로그아웃`, `회원정보수정` 표시. 본문에 사업장명, `수임사업장선택` 버튼, `신규문서`·`반송문서` 건수 표시
- 로그인 뒤에도 메인을 다시 열기 때문에 공지 팝업 창이 또 열림. 내용만 확인하고 닫음
- 사무대행(업무대행) 기관 인증서면 `수임사업장선택`으로 대상 사업장을 고른 뒤 업무 진행. 어느 사업장인지 분명하지 않으면 질문

## 5. 로그인이 안 될 때

| 증상 | 원인 후보 | 조치 |
|---|---|---|
| 로그인 링크를 눌러도 아무 반응 없음 | 키보드보안 설치 확인이 멈춤 | 1단계의 직접 호출 사용 |
| 로딩 이미지만 계속 보임, `127.0.0.1` 요청 없음 | 브라우저의 `기기에 있는 앱` 권한이 허용되지 않음, AnySign4PC 미설치·미실행 | README의 브라우저 설정 전달. 설치 안내가 보이면 사용자에게 설치 요청 |
| `확인` 후 경고창 | 비밀번호 오류, 미등록 인증서 | 경고 문구 확인. 비밀번호 오류면 재시도하지 않고 사용자에게 넘김. 미등록이면 `공동인증서 등록` 메뉴 안내 |
| `businessSignLogin.xx` 이후에도 `로그아웃` 없음 | 화면 반영 지연, 팝업 차단 | 새로고침 후 재확인, 팝업 및 리디렉션 허용 확인 |

- 비밀번호 오류는 1회에서 중단(반복 오류 시 인증서 잠김 위험). 그 밖의 실패는 2회까지 재시도 후 탭을 넘기고 확인한 단계 보고

## 참고

- 로그인한 탭을 닫으면 세션이 끝남(새 탭에서 다시 열면 로그아웃 상태). 로그인 후 작업은 같은 탭에서 이어감. 사용자가 이어서 쓸 경우 탭을 남겨 둠
- 경고·확인 창(`alert`, `confirm`)이 자동으로 처리되어 기록에 안 남을 수 있음. 동작이 이상하면 새 스냅샷과 요청 기록으로 판단
- 백그라운드 탭에서는 화면 캡처가 시간 초과될 수 있음. 로그인 확인은 접근성 스냅샷으로 진행
