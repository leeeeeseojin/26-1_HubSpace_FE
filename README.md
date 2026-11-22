# HubSpace

> 주최자는 신청 명단을 등록하고, 참여자는 링크 하나로 자신의 신청 여부를 확인하는 서비스

2026.01 ~ 02 · 프론트엔드

[서비스](https://hubspacekw.com) · [팀 저장소](https://github.com/26-1-HubSpace-FE/26-1_HubSpace_FE)

## 서비스

1. **등록하기**: 주최자가 CSV나 폼으로 이벤트를 만들고 조회에 쓸 항목을 고릅니다.
2. **공유하기**: 참여자에게 조회 링크를 전달합니다.
3. **확인하기**: 참여자가 정해진 항목을 입력해 신청 여부를 확인합니다.

## 화면

| 관리자 로그인 | 신청 조회 | 조회 결과 |
| :---: | :---: | :---: |
| <img src="docs/images/login.png" width="240" alt="Google 계정으로 시작하는 관리자 로그인 화면"> | <img src="docs/images/search.png" width="240" alt="주최자가 고른 항목으로 만들어진 신청 조회 폼"> | <img src="docs/images/result.png" width="240" alt="입력한 정보로 신청 내역을 확인한 결과 화면"> |

<sub>이 저장소의 코드를 예시 데이터로 실행해 캡처한 화면입니다.</sub>

## 본인 역할 ([leeeeeseojin](https://github.com/leeeeeseojin))

**참여자의 조회 흐름과 관리자 로그인 화면**을 맡았습니다.

| 영역 | 한 일 |
| --- | --- |
| 신청 조회 | 주최자가 고른 항목에 따라 입력 폼을 동적으로 생성 |
| 조회 결과 | 성공·실패 분기, 선택된 항목만 표시, 예시 데이터 기반 조회 흐름 |
| 관리자 로그인 | Google 로그인 진입 화면과 반응형 레이아웃 |
| 공통 컴포넌트 | 그라데이션 레이아웃과 버튼 |

대시보드, 이벤트 생성·상세, 인증 토큰 처리는 다른 팀원들이 주로 구현했습니다.

## 기술

React 19 · React Router 7 · Vite · Axios · CSS · Vercel

## 실행

```bash
pnpm install
pnpm dev
```

API 주소는 환경 변수 `VITE_SERVER_DOMAIN`으로 지정합니다.
