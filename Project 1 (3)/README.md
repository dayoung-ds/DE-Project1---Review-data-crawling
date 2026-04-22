# 올리브영 리뷰 크롤러

올리브영(oliveyoung.co.kr) 클렌징 카테고리 상품 리뷰를 자동 수집하고 Supabase DB에 저장하는 Python 크롤러.

Playwright 브라우저 자동화로 리뷰 페이지의 무한스크롤을 제어하고, 내부 cursor API 응답을 네트워크 레벨에서 인터셉트하여 리뷰 원본 데이터를 수집한다.

---

## `.env` 파일 역할

- **Supabase에 붙기 위한 설정**만 담는 로컬 파일이다 (`SUPABASE_URL`, `SUPABASE_KEY`, 선택적으로 버킷명 등).
- 비밀을 **소스 코드에 넣지 않기 위해** 사용한다. 실행 시 `scraper/db.py`가 프로젝트 루트의 `.env` / `.env.local`을 읽는다.
- **프로젝트 폴더 전체를 공유할 때 `.env`가 이미 포함되어 있으면**, 팀원은 **새로 만들거나 수정하지 않아도 된다** (같은 DB를 공유).

---

## 폴더 전체 공유 시 — 담당자 / 팀원 (최소)

### 담당자 (공유 전)

1. Supabase에 `schema.sql` 등 **공용 DB 준비**가 끝났는지 확인.
2. 공유 묶음에 **`.env`를 넣을지** 결정한다.  
   - **넣음:** 팀원 작업이 가장 적다. **anon 키** 위주로 쓰고, `service_role`은 가능하면 넣지 않는다.  
   - **안 넣음:** 팀원에게 URL/KEY를 **안전한 경로**로 따로 전달하고, 각자 `.env`를 만든다 (`setup.ps1`이 `.env` 없을 때 `.env.example`만 복사한다).
3. (선택) PC별 Phase 3 명령을 정해 노션·채팅에 적어 둔다 (`--product-id-mod` / `--remainder` 또는 `--product-id-min` / `--max`).

### 팀원 (받은 뒤) — **`.env` 포함** 폴더를 받은 경우 (순서)

1. 압축이면 풀고, **프로젝트 루트**가 한 폴더로 유지되게 둔다.  
2. **Python 3.10+** 설치 (Windows는 *Add to PATH*, `python --version` 확인).  
3. **VS Code** → Open Folder → 그 프로젝트 루트.  
4. 터미널에서 **`.\setup.ps1`** (Mac/Linux: `chmod +x setup.sh && ./setup.sh`).  
   PowerShell 실행 막히면: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`  
5. **`.env`는 수정하지 않는다** (담당자가 넣어 준 그대로).  
6. **`python preflight.py`** → `[OK] 환경 점검 통과`.  
7. 담당자가 준 **Phase 3** 명령 실행. 처음에는 **브라우저에서 올리브영 로그인** → `login_state.json` 생성.

**`.env`가 없는 묶음**이면: `setup` 후 `.env.example`을 복사해 `.env`로 만들고 URL/KEY를 채운 뒤 `preflight.py` → Phase 3.

**노션에 그대로 옮길 요약:** `NOTION_팀가이드.md` 참고.

### Phase 3 명령 예시

| 목적 | 명령 |
|------|------|
| 터미널에서 id 범위 입력 | `python main_pipeline.py --phase 3 --ask-product-range` |
| id n~m (포함) | `python main_pipeline.py --phase 3 --product-id-min n --product-id-max m` |
| 6PC 분할 (이 PC = 0번) | `python main_pipeline.py --phase 3 --product-id-mod 6 --product-id-remainder 0` |
| 분할 통계만 | `python main_pipeline.py --phase3-shard-plan 6` |
| 범위 연속 테스트 | `python test_review_one_product.py --product-id-min n --product-id-max m --limit 5` |

---

## 설치 (수동)

자동 스크립트 없이 할 때:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m playwright install chromium
python preflight.py
```

**.env 파일 설정** (`.env.example` 참고):

```env
SUPABASE_URL=https://xxxx.supabase.co
SUPABASE_KEY=<anon key>
SUPABASE_BUCKET=product-images
# SUPABASE_SERVICE_ROLE_KEY=<service_role key>  # DELETE 권한 필요 시
```

**Supabase 초기 설정** (최초 1회):

1. `schema.sql` 전체를 Supabase SQL Editor에서 실행
2. Storage에 `product-images` 버킷 생성 (Public)

---

## 수집 목표

| 항목 | 규모 |
|------|------|
| 카테고리 | 클렌징 5개 |
| 상품 | 카테고리당 10개 (총 50개) |
| 리뷰 | 상품당 최대 200건 (로그인 필요) |
| 총 예상 리뷰 | ~10,000건 |

---

## 실행 방법

### 메인: 3단계 파이프라인 (Supabase 저장)

데이터 정합성을 위해 **카테고리 → 상품 → 리뷰** 순서로 단계적으로 수집한다.

```bash
# 처음 시작 (DB 초기화 포함)
python main_pipeline.py --reset

# 단계별 실행
python main_pipeline.py --phase 1          # 카테고리 5개 저장
python main_pipeline.py --phase 2          # 상품 목록 50개 수집
python main_pipeline.py --phase 3          # 리뷰 수집 (로그인 세션 자동 감지)

# 리뷰 미완료 상품만 재수집
python main_pipeline.py --phase 3 --retry

# 현재 수집 현황 확인
python main_pipeline.py --status
```

로그인 세션이 없을 경우 상품당 ~100건만 수집되므로, Phase 3 전에:

```bash
python save_login.py   # 브라우저 열림 → 로그인 → 자동 저장 (login_state.json)
```

### 상품 이미지 수집 (OCR 대상)

```bash
python main_images.py          # 이미지 미수집 상품만
python main_images.py --all    # 전체 재수집
```

### 키워드 검색 크롤링 (CSV 로컬 저장)

```bash
python main.py                # 대화형 6단계
python main.py --no-headless  # 브라우저 창 표시
```

---

## 프로젝트 구조

```
프로젝트 루트/
├── main_pipeline.py         # 3단계 파이프라인 (카테고리→상품→리뷰, DB 저장)
├── test_review_one_product.py  # Phase 3 범위·연속 수집 테스트
├── preflight.py             # 환경 점검
├── setup.ps1 / setup.sh     # 팀원 초기 설정
├── NOTION_팀가이드.md       # 노션 붙여넣기용 온보딩
├── main.py                  # 키워드 크롤러 (CSV 로컬 저장)
├── main_images.py           # 상품 이미지 수집 → Supabase Storage
├── save_login.py            # 올리브영 로그인 세션 저장
│
├── schema.sql               # Supabase PostgreSQL 스키마
├── requirements.txt
├── .env                     # Supabase URL/키 (공유 시 포함 가능, Git 제외 권장)
├── .env.example
├── login_state.json         # 로그인 세션 캐시 (로컬 생성, Git 제외 권장)
│
├── scraper/
│   ├── category_crawler.py  # 카테고리 페이지 → 상품 목록
│   ├── crawler.py           # 상품 리뷰 페이지 → cursor API 인터셉트
│   ├── parser.py            # API JSON → 정규화 리뷰 dict
│   ├── search.py            # 키워드 검색 → 상품 목록
│   ├── db.py                # Supabase upsert / delete 래퍼
│   ├── image_downloader.py  # 이미지 수집 → Storage 업로드
│   └── exporter.py          # CSV/JSON 로컬 저장
│
└── output/                  # 로컬 크롤링 결과 (main.py 전용)
    └── {키워드}_{타임스탬프}/
        ├── summary.json
        ├── {goodsNo}_상품명.csv
        └── raw/
```

---

## DB 구조

```
categories           → products          → reviews
id, name,               id, category_id,    id, product_id,
disp_cat_no             goods_no, name,     review_id, review_text,
                        brand, price,       star_score, nickname,
                        url,                skin_type, skin_tone,
                        thumbnail_url       like_count, ...

                     → product_images
                        id, product_id,
                        image_url,
                        storage_path (OCR용 공개 URL),
                        image_type (thumbnail|detail)
```

---

## 아키텍처: 네트워크 인터셉트 방식

DOM 파싱이 아닌 **API 응답 직접 수집** 방식을 사용한다.

올리브영 리뷰 페이지는 무한스크롤 시 아래 API를 호출한다:

```
https://m.oliveyoung.co.kr/review/api/v2/reviews/cursor
```

Playwright의 `page.on('response')` 이벤트로 이 응답을 가로채 raw JSON을 수집한다.

```python
async def _on_response(response: Response) -> None:
    if "review" in response.url and "cursor" in response.url:
        body = await response.json()
        raw_responses.append(body)
```

장점: HTML 구조 변경에 영향 받지 않음 / API 원본 데이터이므로 누락 없음 / DOM에 렌더링되지 않는 숨겨진 필드도 수집 가능

---

## 수집 데이터 필드

| 필드 | 출처 | 예시 |
|------|------|------|
| `review_id` | `reviewId` | `57508815` |
| `review_text` | `content` | "좋다는 사람들 많길래..." |
| `star_score` | `reviewScore` | `5` |
| `nickname` | `profileDto.memberNickname` | "오구냥" |
| `review_date` | `createdDateTime` | "2026.04.09" |
| `skin_type` | `profileDto.skinType` → 한글 | "복합성" |
| `skin_tone` | `profileDto.skinTone` → 한글 | "웜톤" |
| `purchase_option` | `goodsDto.optionName` | "" |
| `like_count` | `recommendCount` | `71` |
| `has_photo` | `hasPhoto` | `true` |
| `is_repurchase` | `isRepurchase` | `false` |
| `review_type` | `reviewType` | `"NORMAL"` / `"OFFLINE"` |
| `review_images` | `photoReviewList[].imagePath` | `"https://image.oliveyoung..."` |

피부타입: `A01`=건성, `A02`=중성, `A03`=복합성, `A04`=지성  
피부톤: `B01`=쿨톤, `B02`=웜톤, `B03`=뉴트럴, `B04`=잘 모르겠어요

---

## 제약 사항

- **비로그인 리뷰 제한**: 상품당 약 100건까지 수집 가능 (API가 `loginRequired: true` 반환)
- **RLS/DELETE**: Supabase anon 키는 RLS 정책에 따라 DELETE가 제한될 수 있음. `SUPABASE_SERVICE_ROLE_KEY` 또는 SQL Editor의 `TRUNCATE` 사용
- 올리브영 사이트 업데이트 시 DOM 셀렉터나 API 구조 변경 가능

---

## CLI 옵션 요약

### `main_pipeline.py`

| 옵션 | 설명 |
|------|------|
| `--phase {1,2,3}` | 실행할 단계 (생략 시 전체) |
| `--reset` | DB 전체 초기화 후 실행 |
| `--status` | 수집 현황 확인 |
| `--retry` | Phase 3에서 미완료 상품만 재수집 |
| `--product-id-min` / `--product-id-max` | Phase 3: DB `products.id` 구간 (끝값 포함) |
| `--product-id-mod` / `--product-id-remainder` | Phase 3: 여러 PC 분할 (`id % mod == remainder`) |
| `--ask-product-range` | Phase 3 직전 터미널에서 최소·최대 id 입력 |
| `--phase3-shard-plan N` | `id % N` 분할 통계만 출력 후 종료 |
| `--login` | 기존 `login_state.json` 덮어쓰고 재로그인 |
| `--no-login` | 세션 파일 없을 때 브라우저 없이 비로그인 Phase 3 |
| `--no-headless` | 브라우저 창 표시 |
| `-v` | 디버그 로그 |

### `main.py`

| 옵션 | 설명 |
|------|------|
| `--no-headless` | 브라우저 창 표시 |
| `-v` | 디버그 로그 |
