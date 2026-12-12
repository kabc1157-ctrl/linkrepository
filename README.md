# 모아 — 링크 수집·요약·메모

아이폰에서 링크를 저장하고, Google Sheets를 처리 대기열로 사용하며, Notion에 요약과 메모를 보관하는 개인 웹앱입니다.

## 동작 흐름

1. 웹앱에 URL을 저장하면 Google Sheets `Links` 탭에 `pending` 행이 추가됩니다.
2. 로컬 n8n이 `GET /api/jobs/pending`을 주기적으로 조회합니다.
3. n8n이 Apify로 콘텐츠를 추출하고 AI 요약을 만든 뒤 `POST /api/jobs/{id}/complete`에 제목과 요약을 보냅니다.
4. 서버가 Notion에 항목을 생성하거나 갱신합니다. 성공한 경우에만 시트 행을 `ready`로 바꿉니다.
5. 웹앱이 Notion 요약을 보여주고, 작성한 메모를 같은 Notion 항목에 저장합니다.

## 연결 준비

### Google Sheets

Google Cloud에서 Sheets API를 켠 뒤 서비스 계정을 만들고 JSON 키를 발급합니다. [앱 전용 Google Sheet](https://docs.google.com/spreadsheets/d/1EkTRk_1Gdh8K4EZKMBrPAESx2OiPkkBGMfsUwecX-HI/edit)의 `Links` 탭이 준비되어 있습니다. 서비스 계정 이메일에 이 시트를 편집 권한으로 공유해야 합니다.

| id | url | type | status | title | notionPageId | createdAt | updatedAt | error |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

### Notion

[앱 전용 Notion 데이터베이스](https://app.notion.com/p/434e78cebac6813c91d8cec38d331f63)가 준비되어 있습니다. Notion Integration에 이 데이터베이스를 공유해야 합니다. 속성 이름과 유형은 정확히 아래와 같아야 합니다.

| 속성 | 유형 |
| --- | --- |
| Name | 제목 |
| URL | URL |
| Summary | 텍스트 |
| Memo | 텍스트 |
| Link ID | 텍스트 |

### Vercel 환경변수

Vercel 프로젝트의 Production 환경에 아래 값을 설정합니다. 키를 GitHub 파일이나 브라우저 코드에 넣지 마세요.

- `GOOGLE_SHEET_ID`: 시트 URL의 ID
- `GOOGLE_SHEET_TAB`: 탭 이름, 기본값 `Links`
- `GOOGLE_SERVICE_ACCOUNT_JSON`: 서비스 계정 JSON 전체 또는 그 JSON의 Base64 값
- `NOTION_TOKEN`: Notion Integration 토큰
- `NOTION_DATA_SOURCE_ID`: 링크 전용 데이터 소스 ID (`434e78ce-bac6-817e-84d7-000b878d2e7a`)
- `APP_PASSWORD`: 웹앱 로그인 비밀번호
- `SESSION_SECRET`: 세션 서명용 긴 무작위 문자열
- `WORKFLOW_API_KEY`: n8n 전용 긴 무작위 문자열

## n8n HTTP 노드

모든 n8n 요청에는 `Authorization: Bearer <WORKFLOW_API_KEY>` 헤더를 사용합니다.

- 대기 작업: `GET https://<도메인>/api/jobs/pending`
- 분석 시작: `POST https://<도메인>/api/jobs/<id>/processing`, JSON `{}`
- 완료: `POST https://<도메인>/api/jobs/<id>/complete`, JSON `{"title":"제목","summary":"한국어 요약"}`
- 실패: `POST https://<도메인>/api/jobs/<id>/fail`, JSON `{"error":"실패 원인"}`

n8n에서는 Schedule Trigger → 대기 작업 조회 → 항목별 Apify Actor → 요약 모델 → 완료 API 순서로 구성합니다. 유튜브·인스타그램·일반 문서의 Actor 입력과 추출 가능 범위는 선택한 Actor에 맞춰 설정해야 합니다. 30분 넘게 `processing`인 행은 다시 대기 목록에 나타납니다. 완료 API는 동일 `Link ID`를 가진 Notion 항목을 찾아 갱신하므로 재시도할 수 있습니다.

## 아이폰 공유

공유 시트에 iOS 단축어를 추가해 URL을 `https://<도메인>/?url=<URL 인코딩한 공유 링크>`로 열면 웹앱이 자동 저장합니다. 첫 사용 시 웹앱 로그인 비밀번호를 입력해야 합니다.

## 현재 범위

코드에는 Apify Actor와 요약 모델의 자격 증명이 포함되지 않습니다. n8n 워크플로에서 연결해야 합니다. Google Sheets, Notion, Vercel 환경변수 연결 전에는 저장 API가 동작하지 않습니다.
