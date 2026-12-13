---
name: "nps-edi-login"
description: "국민연금 EDI(edi.nps.or.kr) 사업장 공동인증서(하드디스크/이동식) 로그인과 로그인 실패 진단. 사업장관리번호 입력, 약관 동의, RaonSecure KSBiz 인증서 창에서 인증서 선택, 비밀번호 관리자 항목으로 비밀번호 입력, nexacro 화면 로딩과 로그인 성공 확인, 인증서 목록이 안 뜨는 증상의 원인 구분. '국민연금 EDI 로그인', '연금 EDI 인증서 로그인', '국민연금 EDI 로그인이 안 돼' 요청과 결정내역·신고·증명서 작업 전 로그인이 필요할 때 사용. 금융인증서(클라우드), 개인 국민연금 사이트 제외."
---

# 국민연금 EDI 사업장 공동인증서 로그인

## 범위와 안전 수칙

- 스킬 범위는 로그인까지. 신고·증명서 신청·업무사업장 선택은 사용자가 요청한 경우에만 진행
- NPKI 폴더는 존재 여부와 폴더명만 확인. `signPri.key`, `.pfx` 파일 열람·복사·업로드 금지
- 비밀번호 값은 읽지 않음(`inputValue`, `evaluate`로 확인 금지). 채워졌는지는 새 스냅샷으로만 확인
- 로그와 결과 보고에 사업장관리번호 전체, 인증서 일련번호, 비밀번호 미기재. 인증서는 용도와 만료일로 지칭
- 소프트웨어 설치, 로컬 서비스 재시작, 브라우저 설정 변경은 사용자에게 안내만 함

## 0. 준비

- 사업장관리번호(11자리): 사용자에게 받음. 사업자등록번호 10자리 뒤에 1자리가 붙는 형식이 흔하지만 추정값은 사용자 확인 후 사용
- 업무대행기관은 대행기관 자신의 사업장관리번호로 로그인하면 로그인 뒤 위탁사업장 목록이 나옴
- 열린 탭 중 edi.nps.or.kr 탭이 있으면 연결. 상단에 `로그아웃`이 보이면 이미 로그인된 상태이므로 종료

## 1. 사업장관리번호와 약관

- 메인 화면 `사업장 관리번호` 칸(`#txtBplcMngNo`)에 숫자만 입력. 화면이 `000-00-00000-0` 형식으로 바꿔 줌
- `로그인` 클릭. 빈 칸이나 자릿수 오류는 알림 모달로 표시
- 약관동의 모달에서 `전체동의`(`#termsAllAgreement`) 체크 후 `공동인증` 링크 클릭
- **주의:** 이 사이트의 모달(`div.modal-wrapper.<이름>-modal`)은 화면에 떠 있어도 접근성 트리에서 숨김으로 나옴. CSS 선택자와 `force: true` 클릭 사용

```js
await page.waitForSelector('#txtBplcMngNo', { state: 'attached' });
await page.locator('#txtBplcMngNo').fill('<사업장관리번호 11자리>');
await page.evaluate(() => btnLoginClick());
const terms = page.locator('.terms-modal:not(.agree-modal)');
await terms.locator('#termsAllAgreement').check({ force: true });
await terms.getByRole('link', { name: '공동인증', exact: true }).click({ force: true });
```

- `공동인증` 클릭 시 `getBplcNo.do`로 번호를 먼저 확인함. "사업장관리번호를 정확하게 입력하세요" 알림이 뜨면 번호 오류이므로 사용자에게 확인 요청

## 2. 인증서 고르기

- 인증서 창: RaonSecure KSBiz "전자 서명 작성" iframe(`raonnx/ksbiz/cxsign/theme/ksbiz/ksbizpure.html`). 처음에는 `브라우저` 탭이 열려 있음
- `하드디스크` 탭 클릭. 목록은 내 PC의 CrossEX 서비스를 거쳐 몇 초 뒤에 뜸. 30초까지 기다림
- 사업자등록번호로 발급된 사업장 인증서 선택. `범용(기업)` 우선, 그다음 사용자가 지정한 인증서
- 실제 선택 행은 `tr.w2ui-selected`로 확인. 행은 접근성 트리에서 generic 요소로만 보임
- 새로고침 뒤에는 예전 `ksbizpure.html` 프레임이 `page.frames()`에 남음. 가장 마지막 프레임을 쓰거나 스냅샷 ref로 클릭

```js
let ks = null;
for (let i = 0; i < 20 && !ks; i++) {
  await sleep(1500);
  for (const f of page.frames().filter(f => f.url().includes('ksbizpure'))) {
    const n = await f.evaluate(() => document.querySelectorAll('tr.w2ui-odd, tr.w2ui-even').length).catch(() => 0);
    if (n) { ks = f; break; }
  }
}
if (!ks) throw new Error('하드디스크 인증서 목록 없음: 5단계 확인');
const USAGE = '범용(기업)';
await ks.locator('tr').filter({ hasText: USAGE }).first().click();
const picked = await ks.evaluate(() =>
  [...document.querySelectorAll('tr.w2ui-selected')].map(tr => tr.innerText.replace(/\s+/g, ' ').trim()).filter(Boolean));
console.log(picked); // 한 건, 고른 용도와 일치해야 함
```

## 3. 비밀번호 입력 (인라인 자동완성 제안으로만)

**금지:** 인증서 암호 칸에 `passwordManager.fillItemField` 사용 금지. `locator.fill`/`type`으로 직접 입력하는 것도 금지. 홈택스에서 같은 방식으로 인증서 선택창이 `확인` 전에 닫히고 서명 요청이 나가지 않은 사례 있음(2회 연속)

**사용 방법:** 인증서 암호 칸을 클릭해 Aside Vault 인라인 제안을 띄우고, 제안 목록에서 이 사이트(국민연금 EDI)용 인증서 비밀번호 항목 버튼을 클릭. 다른 사이트 항목(예: 홈택스 인증서 로그인)은 고르지 않음

- **탭을 앞으로 가져온 뒤 진행:** 백그라운드 탭에서는 칸을 클릭해도 자동완성 제안이 뜨지 않음(국민연금 EDI에서 확인). 칸 클릭 전에 `await page.bringToFront()`

```js
await page.locator('<최신 스냅샷의 인증서 암호 칸 ref>').click();
const s = await snapshot(page, { interactive: true });
console.log(s.diff);
// iframe [origin="Aside Vault"] > dialog "Aside 인라인 제안" 안에서 국민연금 EDI 인증서 항목 버튼 ref를 찾아 클릭
await page.locator('<국민연금 EDI 인증서 항목 제안 버튼 ref>').click();
const s2 = await snapshot(page, { interactive: true });
console.log(s2.diff); // 제안창만 사라지고 인증서 창(확인 링크)은 남아 있어야 함
```

- 비밀번호 칸은 스냅샷의 "인증서 암호를 입력해 주세요" 바로 아래 textbox
- 제안 클릭 후 인증서 창이 남아 있으면 바로 4단계. 닫혔으면 2단계부터 다시
- 제안 목록이 안 뜨면 칸을 한 번 더 클릭. 그래도 없거나 국민연금 EDI 항목이 목록에 없으면 `fillItemField`로 우회하지 말고, 항목에 `https://edi.nps.or.kr` 추가를 요청하거나 `handOff(page, { reason })`로 넘기고 턴 종료. 사용자가 응답할 수 없는 실행이면 중단하고 사유 보고
- 제안 목록에는 현재 사이트 주소가 저장된 항목만 뜸. 항목 제목이 `New Login`처럼 사이트명이 없을 수 있으므로, 목록에 다른 사이트 항목(예: 홈택스 인증서 로그인)이 섞여 있으면 고르지 않고 이 사이트 주소가 저장된 항목을 고름
- 자동완성 제안을 닫으려고 `Escape` 누르기 금지(인증서 창까지 닫힐 수 있음)
- 비밀번호는 채팅으로 묻지 않음

## 4. 확인 클릭과 성공 확인

- 인증서 창의 `확인` 링크 클릭
- 정상 흐름: `chkPassword.do` → `nexacro/index.html`로 이동
- nexacro 화면이 흰 화면으로 멈추면(`div` 0개) 새로고침 1회. 로그인 세션은 유지됨
- 성공 기준: 상단 `로그아웃`, `사업장전환` 표시. 화면 내용은 nexacro라 스냅샷보다 `document.body.innerText`로 읽는 편이 정확함
- 업무대행기관이면 로그인 직후 "업무사업장 선택" 팝업에 위탁사업장 목록(사업장관리번호, 사업장명, 설정)이 뜸. 사용자가 지정한 사업장이 없으면 선택하지 않고 그대로 둠
- 사이트 자체 비밀번호 확인·신규 등록 모달(`pwd-input-modal`, `new-pwd-input-modal`)이 뜨면 새 비밀번호를 만들지 말고 사용자에게 넘김

## 5. 실패할 때

| 증상 | 원인 후보 | 조치 |
|---|---|---|
| "사업장관리번호를 정확하게 입력하세요" | 번호 오류, 국민연금 미가입 사업장 | 사용자에게 번호 확인 요청 |
| 하드디스크 목록이 비고 "인증서 프로그램 설치페이지로 이동" 알림 | CrossEX 서비스 응답 없음. 다른 KSBiz 사이트(예: 위택스)의 전자서명 창이 비밀번호 입력 대기로 열려 있으면 서비스가 묶임 | 설치 알림은 `취소`. 다른 사이트의 대기 중인 서명 창이나 탭을 닫은 뒤 재시도. 계속되면 PC 재시작 또는 S/W 설치 안내 |
| 목록이 아예 안 뜨고 알림도 없음 | 브라우저의 루프백 접근 차단 | README의 브라우저 설정 전달 |
| 자동완성 제안에 국민연금 EDI 항목 없음 | 비밀번호 관리자 항목에 사이트 주소 없음 | 항목에 `https://edi.nps.or.kr` 추가 요청 |
| 확인 후 흰 화면 | nexacro 초기 로딩 멈춤 | 새로고침 1회 후 `로그아웃` 확인 |

- 비밀번호 오류는 1회에서 중단(반복 오류 시 인증서 잠김 위험). 그 밖의 실패는 2회까지 재시도 후 탭을 넘기고 확인한 단계 보고
- KSBiz 사이트(위택스 프로그램 창, 국민연금 EDI)는 같은 CrossEX 서비스를 씀. 여러 사이트를 동시에 로그인할 때는 한 사이트의 서명 창을 끝내거나 닫은 뒤 다음 사이트 진행

## 참고

- 백그라운드 탭의 nexacro 화면은 그려지지 않거나 캡처가 흰 화면으로 나올 수 있음. 로그인 확인은 `innerText`와 요청 기록으로 진행
