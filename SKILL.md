---
name: "hometax-login"
description: "국세청 홈택스(hometax.go.kr) 사업자 공동인증서(하드디스크/이동식) 로그인과 로그인 실패 진단. 드림시큐리티 MagicLine 인증서 선택창에서 인증서 선택, 비밀번호 관리자 항목으로 비밀번호 입력, 로그인 성공 확인, 확인을 눌러도 창만 닫히는 증상의 원인 구분. '홈택스 로그인', '홈택스 공동인증서', '홈택스 로그인이 안 돼' 요청과 세금계산서·신고·조회 작업 전 로그인이 필요할 때 사용. 개인 간편인증, 금융인증서(클라우드), 홈택스 앱 제외."
---

# 홈택스 사업자 공동인증서 로그인

## 범위와 안전 수칙

- 스킬 범위는 로그인까지. 신고·납부·발급·수임 화면은 사용자가 요청한 경우에만 진행
- NPKI 폴더는 존재 여부와 폴더명만 확인. `signPri.key`, `.pfx` 파일 열람·복사·업로드 금지
- 비밀번호 값은 읽지 않음(`inputValue`, `evaluate`로 확인 금지). 채워졌는지는 새 스냅샷으로만 확인
- 로그와 결과 보고에 사업자등록번호 전체, 인증서 일련번호, 비밀번호 미기재. 인증서는 용도와 만료일로 지칭

## 0. 현재 상태 확인

- 열린 탭 중 hometax.go.kr 탭이 있으면 연결, 없으면 `https://hometax.go.kr` 열기
- 작성 중인 화면(신고서, 발급 입력)이 아닐 때만 새로고침. 작성 중이면 새 탭에서 `https://hometax.go.kr`을 열어 확인
- 상단에 `로그아웃` 링크가 있으면 이미 로그인된 상태이므로 종료
- 일정 시간 사용하지 않으면 자동 로그아웃됨. 예전 스냅샷의 로그인 상태는 판단 근거에서 제외

## 1. 인증서 선택창 열기

- 로그인 영역에서 이름에 `공동`과 `금융인증`이 들어간 링크 클릭(화면 개편에 따라 문구가 조금 다름)
- 아이디 로그인 후 인증서로 추가 인증하는 경로는 피함. 응답은 정상인데 로그아웃 상태로 남은 사례 있음(1회 관찰)
- 인증서 선택창은 `ML4Web/Child.html` iframe 안에 뜸. "잠시만 기다려 주세요." 문구만 보이면 2~3초 간격으로 최대 5회 재스냅샷. 계속 같으면 보안 프로그램 설치 안내가 떴는지 확인

## 2. 인증서 고르기

- 인증서 위치 탭에서 `하드디스크/이동식` 선택
- 사업자등록번호로 발급되고 홈택스에 등록된 인증서 선택. 우선순위: 사용자가 지정한 인증서 > `전자세금용` > `범용기업`
- `은행/신용카드/보험용` 기업 인증서: 홈택스에 등록되어 있으면 로그인은 되지만 전자(세금)계산서 발급 불가. 미등록 인증서는 로그인 불가
- 소유자명이 같은 인증서가 여러 개면 용도, 발급기관, 만료일로 구분. 고를 인증서가 분명하지 않으면 사용자에게 질문
- **주의:** 접근성 트리에서는 모든 행이 "선택됨"으로 표시됨. 실제 선택 행은 셀 클래스 `MLjqui-grid-cell-selected`로 확인

```js
const ml = page.frames().find(f => f.url().includes('ML4Web/Child.html'));
if (!ml) throw new Error('인증서 선택창 iframe 없음: 재스냅샷');
const OWNER = '소유자명 일부';   // 정규식 아님, 화면 문구 그대로
const USAGE = '전자세금';        // 용도 열 문구(예: 전자세금, 범용기업)
const row = ml.locator('tr').filter({ hasText: OWNER }).filter({ hasText: USAGE });
const n = await row.count();
if (n !== 1) throw new Error(`인증서 행 ${n}건: 만료일·발급기관으로 구분`);
await row.getByRole('link').first().click();
const picked = await ml.evaluate(() =>
  [...document.querySelectorAll('tr:has(> td.MLjqui-grid-cell-selected)')]
    .map(tr => tr.innerText.replace(/\s+/g, ' ')));
console.log(picked); // 한 건, 고른 용도와 일치해야 함
```

- 목록이 비어 있으면 인증서 위치를 사용자에게 확인
  - Windows: `%USERPROFILE%\AppData\LocalLow\NPKI`
  - macOS: `~/Library/Preferences/NPKI`
  - 이동식 디스크: 드라이브 최상위 `NPKI` 폴더
  - `.pfx`/`.p12` 파일만 있는 경우: `브라우저` 탭의 `인증서 찾기`로 불러오기 가능. 브라우저에 인증서가 저장되므로 사용자 동의 후 사용자가 직접 진행

## 3. 비밀번호 입력 (인라인 자동완성 제안으로만)

**금지:** 인증서 비밀번호 칸에 `passwordManager.fillItemField` 사용 금지. 값은 들어가지만 인증서 선택창이 `확인` 전에 저절로 닫히고 `127.0.0.1` 서명 요청도 나가지 않음(2회 연속 실패 관찰). `locator.fill`/`type`으로 직접 입력하는 것도 금지.

**사용 방법:** 비밀번호 칸을 클릭해 Aside Vault 인라인 제안을 띄우고, 제안 목록에서 인증서 항목 버튼을 클릭.

- **탭을 앞으로 가져온 뒤 진행:** 백그라운드 탭에서는 칸을 클릭해도 자동완성 제안이 뜨지 않음(국민연금 EDI에서 확인). 칸 클릭 전에 `await page.bringToFront()`

```js
const ml = page.frames().find(f => f.url().includes('ML4Web/Child.html'));
await ml.getByPlaceholder('가상키보드를 사용하면 안전하게 보호됩니다.').click(); // 비밀번호 칸 클릭
const s = await snapshot(page, { interactive: true });
console.log(s.diff);
// iframe [origin="Aside Vault"] > dialog "Aside 인라인 제안" 안에서
// 제목에 '인증서'가 들어간 버튼(예: "저장된 로그인 정보 홈택스 인증서 로그인 채우기")의 ref를 찾아 클릭
await page.locator('<인증서 항목 제안 버튼 ref>').click();
const s2 = await snapshot(page, { interactive: true });
console.log(s2.diff); // 제안창만 사라지고 인증서 선택창(확인 버튼)은 그대로 남아 있어야 함
```

- 제안 클릭 후 인증서 선택창이 남아 있는지 확인하고 바로 4단계로 진행. 선택창이 닫혔으면 1단계부터 다시
- 제안 목록이 안 뜨면 비밀번호 칸을 한 번 더 클릭. 그래도 없으면 `fillItemField`로 우회하지 말고 `handOff`
- 저장 항목 확인이 필요하면 `passwordManager.listItems`로 제목만 조회(값 조회 금지)
- 아이디 로그인 항목(사용자명이 있는 항목)과 인증서 항목을 혼동하지 않음
- 저장 항목 없음: 채팅으로 비밀번호를 묻지 않음. `handOff(page, { reason })`로 탭을 넘기고 턴 종료. 사용자가 응답할 수 없는 실행(예약 작업, 하위 에이전트)이면 중단하고 사유 보고
- 자동완성 제안을 닫으려고 `Escape` 누르기 금지(인증서 선택창까지 닫힘)
- `확인` 클릭이 "Element is not visible" 오류를 내도 로그인이 진행됐을 수 있음. 재클릭 전에 새 스냅샷으로 팝업·메뉴 변화를 먼저 확인

## 4. 확인 클릭과 성공 확인

`확인`을 누르기 전에 요청 감시를 걸어 둠. 요청 본문(서명값)은 출력하지 않음.

```js
const seen = [];
page.on('request', r => /127\.0\.0\.1|pubcLogin|permission\.do/.test(r.url()) && seen.push(r.method() + ' ' + r.url().split('?')[0]));
page.on('requestfailed', r => r.url().includes('127.0.0.1') && seen.push('FAILED ' + r.failure()?.errorText));
// 확인 클릭 후 console.log(seen)
```

- 정상 흐름: 내 PC의 보안 프로그램(`https://127.0.0.1:<포트>`)으로 POST → `pubcLogin.do` → `permission.do`
- 성공 기준: 상단 `로그인` 링크가 `로그아웃`으로 바뀜
- 로그인 직후 안내 팝업이 뜨면 내용을 읽고 처리. 세무대리인 계정이면 "세무대리 관리번호로 로그인 하시겠습니까?" 팝업 표시. 수임 업체 업무 요청이면 확인, 자기 회사 업무면 취소, 판단할 수 없으면 질문

## 5. 확인 후 창만 닫히고 로그인되지 않을 때

오류 메시지가 없으므로 요청 기록으로 원인 구분.

| 증상 | 원인 후보 | 조치 |
|---|---|---|
| `127.0.0.1` 요청 없음 또는 실패 | 브라우저의 루프백 접근 차단, 보안 프로그램(MagicLine) 미설치·미실행 | README의 브라우저 설정 전달. 설치 안내가 보이면 사용자에게 설치 요청 |
| `127.0.0.1` 요청은 있는데 `pubcLogin.do` 없음 | 의도와 다른 인증서 선택, 홈택스 미등록 인증서, 비밀번호 오류 | 셀 클래스로 선택 행 재확인, iframe 안 경고 문구 확인. 비밀번호 오류면 재시도하지 않고 사용자에게 넘김 |
| `pubcLogin.do`는 있는데 `로그아웃` 안 보임 | 팝업 차단, 로그인 상태가 화면에 늦게 표시됨 | 새로고침 후 재확인, 팝업 및 리디렉션 허용 확인 |

- 비밀번호 오류는 1회에서 중단(반복 오류 시 인증서 잠김 위험). 그 밖의 실패는 2회까지 재시도 후 탭을 넘기고 확인한 단계 보고

## 참고

- 백그라운드 탭에서는 `page.screenshot`이 자주 시간 초과됨. 로그인 확인은 접근성 스냅샷으로 진행. 캡처가 꼭 필요하면 탭을 앞으로 가져온 뒤 시도
