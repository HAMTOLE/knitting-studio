# 뜨개 작업실 (knitting-studio)

뜨개 프로젝트 · 보유 실 · 도안 · 게이지 계산을 한 화면에서 쓰는 개인 웹앱입니다.
깃허브 페이지: <https://hamtole.github.io/knitting-studio/>

## 무엇을 하는 앱인가

- **작업실** — 지금 뜨는 작품(노션 `진행중`), 다음에 할 단계 체크리스트, 진행률, 작품 코멘트, 사진 추가, 완료 처리(사용 길이·무게·한 줄 코멘트·완성 사진 함께 기록), 그리고 노션 `✅ 은비 오늘 할 일` 중 뜨개 관련 항목.
- **실·도안 매칭** — 보유 실(또는 직접 입력한 100g당 m·총 m·혼용률)과 내 스와치 게이지로, 도안 DB에서 실 굵기·소요량·게이지가 맞는 도안을 추리고 필요한 볼/콘 수를 계산합니다.
- **게이지·사이즈** — 도안 원작 게이지와 내 스와치를 비교해 콧수·단수 오차(%), 바늘 조절 조언, 내 게이지 기준 예상 완성 가슴둘레, 원하는 둘레에 가장 가까운 사이즈를 역산합니다.
- **모아보기** — 도안 · 보유 실 · 지난 작품을 공식 썸네일과 핵심 스펙(100g당 m·게이지)으로 모아 보고 검색합니다. 카드마다 바로 **코멘트**를 남길 수 있고, 완성작은 **사용 길이·무게**를 보여 주고 고칠 수 있습니다.
- **코멘트** — 작품은 노션 `기타` 칸, 보유 실은 `사용 후기` 칸, 도안은 도안 페이지 본문의 `💬 코멘트 · …` 문단에 저장됩니다.
- **완성 기록** — `완료 처리`에서 사용 길이(m)·무게(g)·완성 사이즈·한 줄 코멘트·사진을 함께 넣으면 노션 `완성 무게` 칸에 `322g / 1,150m` 형태로 기록됩니다.

계산·비교는 모두 브라우저에서 하므로 앱을 쓰는 동안 피클 사용량은 들지 않습니다.
노션 읽기/쓰기만 Cloudflare Worker(`/knitting/*`)를 거칩니다.

## 개인정보 · 보안

- 이 저장소는 공개되어 있습니다. **개인 기록·비밀키는 저장소에 없습니다.**
- 앱은 열람 키(`X-Knit-Key`)를 한 번 입력받아 브라우저 localStorage에만 두고, Worker로 노션 DB를 읽고 씁니다.
- `data/patterns.json`은 Ravelry·브랜드 스토어에 공개된 도안 스펙(게이지·사이즈·소요량)만 담았습니다.
- 예시 화면(`?demo=1`)은 가상의 샘플 작품·실만 씁니다.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 전체(화면·계산·노션 연동) |
| `data/patterns.json` | 도안 원작 스펙 — 100g당 m·원작 게이지·사이즈별 가슴둘레/소요량 |
| `manifest.webmanifest`, `icon-*.png` | 홈 화면에 추가할 때 쓰는 아이콘 |
| `README.md` | 이 문서 |

## Worker API (Cloudflare `family-notion`)

| 경로 | 설명 |
| --- | --- |
| `GET /knitting/bootstrap` | 프로젝트·도안·보유 실·뜨개 할 일·단계·사진·코멘트를 한 번에 |
| `PATCH /knitting/project/:id` | 진행상황·시작일·완료일·기타 메모·완성 길이/무게(`usedM`·`usedG`)·완성 사이즈 |
| `PATCH /knitting/pattern/:id` | 도안 코멘트 `{comment}` — 도안 페이지 본문 문단에 저장 |
| `PATCH /knitting/yarn/:id` | 보유 실 코멘트 `{comment}` — `사용 후기` 칸에 저장 |
| `POST /knitting/project/:id/steps` | 다음에 할 단계 추가 |
| `PATCH /knitting/project/:id/steps/:blockId` | 단계 체크 |
| `DELETE /knitting/project/:id/steps/:blockId` | 단계 지우기 |
| `POST /knitting/project/:id/photo` | 사진(960px·120KB 이하) 노션 업로드 |
| `POST /knitting/todo` · `PATCH /knitting/todo/:id` | 뜨개 할 일 추가·완료 |

모든 `/knitting/*` 요청은 `X-Knit-Key` 헤더가 필요합니다.
