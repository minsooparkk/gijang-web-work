# 기장-web작업

기장 업무 중 웹사이트에서 하는 작업을 Aside 브라우저가 대신 진행하는 스킬 모음입니다. 스킬 하나가 폴더 하나이고, 폴더마다 사용법(`README.md`)과 작업 절차(`SKILL.md`)가 들어 있습니다.

## 로그인

| 스킬 | 사이트 | 하는 일 |
|---|---|---|
| [hometax-login](hometax-login) | 국세청 홈택스 | 사업자 공동인증서 로그인, 실패 원인 진단 |
| [wehago-login](wehago-login) | 더존 WEHAGO, WEHAGO T | 아이디 로그인, 이메일 인증코드 2단계 인증 |
| [comwel-total-login](comwel-total-login) | 근로복지공단 고용·산재보험 토탈서비스 | 사업자 공동인증서 로그인, 실패 원인 진단 |
| [nhis-edi-login](nhis-edi-login) | 국민건강보험공단 EDI | 사업장 공동인증서 로그인, 키보드보안 멈춤 우회 |
| [nps-edi-login](nps-edi-login) | 국민연금 EDI | 사업장 공동인증서 로그인, 인증서 목록 미표시 진단 |
| [vault-click-login](vault-click-login) | 보안 프로그램이 걸린 사이트 공통 | Vault 비밀번호 입력 방식 선택(자동 채우기 명령 또는 칸 클릭 후 제안 선택), 막힐 때 기준 |

## 신고 준비

| 스킬 | 사이트 | 하는 일 |
|---|---|---|
| [wehago-web-vat](wehago-web-vat) | WEHAGO T 웹(Smart A 10) | 부가가치세 신고 준비: 수집 자료 계정·공제 정리, 홈택스 대조, 신고서 마감, 전자신고 파일 제작 |
| [wehago-web-withholding-tax](wehago-web-withholding-tax) | WEHAGO T 웹(Smart A 10) | 매월 원천세 신고 준비: 급여·사업소득 입력, 4대보험 대조, 신고서 마감, 전자신고 파일 제작 |

## 자료제출·지원금·서류

| 스킬 | 사이트 | 하는 일 |
|---|---|---|
| [kofind-submit](kofind-submit) | 파인드시스템(KOfind) | 수임 고객 재무제표·신고자료를 은행·보증기관·공공기관에 전송 |
| [sme-certificate-filing](sme-certificate-filing) | 중소기업현황정보시스템(sminfo) | 중소기업·소상공인 확인서 자료제출, 신청 안내 |
| [durunuri-support](durunuri-support) | 토탈서비스, 4대사회보험 정보연계센터 | 두루누리 사회보험료 지원 대상 확인, 신청 |
| [employment-subsidy-guide](employment-subsidy-guide) | 고용24 | 고용장려금 대상 여부, 필요 서류, 신청 경로 안내 |
| [small-business-loan-docs](small-business-loan-docs) | 소진공, 지역신용보증재단 | 소상공인 대출 서류 준비, 제출 화면 안내 |

## 스킬 사이 연결

- hometax-login, comwel-total-login, nhis-edi-login, nps-edi-login, wehago-login: 비밀번호 입력에 vault-click-login 사용
- durunuri-support: 토탈서비스 로그인에 comwel-total-login 사용
- sme-certificate-filing: 자료제출에 kofind-submit 사용
- small-business-loan-docs: 기관이 KOfind 전송을 요구하면 kofind-submit 사용
- wehago-web-vat: 로그인에 wehago-login, hometax-login 사용
- wehago-web-withholding-tax: 로그인에 wehago-login, hometax-login, nhis-edi-login, nps-edi-login 사용

## 설치

- 쓰려는 스킬 폴더를 통째로 Aside 사용자 스킬 폴더에 복사
- 연결된 스킬이 있으면 함께 복사
- 스킬별 준비물과 사전 설정은 각 폴더의 `README.md` 확인

## 공통 주의

- 인증서 비밀번호와 로그인 비밀번호는 Aside Vault 자동완성으로만 입력. 인증서 암호창은 칸 클릭 후 제안 선택으로만(vault-click-login)
- 신고·전송·신청처럼 밖으로 나가는 마지막 단계는 요청에 명시된 경우에만 진행
- 화면 경로와 지원 요건은 바뀔 수 있음. 스킬 내용과 실제 화면이 다르면 실제 화면 기준
