# 리뷰 수집 — 팀원 가이드

담당자가 **GitHub Private 저장소**에 초대해 주면, **클론만 하면 `.env`까지 같이 내려옵니다.** (저장소에 포함된 설정을 그대로 쓰는 방식입니다.)  
ZIP으로 프로젝트 폴더를 받는 방법도 가능합니다. 아래 순서대로 하면 됩니다. **`products.id`는 Supabase DB의 상품 번호**이며, 아래 표에 적힌 **본인 구간만** 수집합니다.

---

## 1. 미리 설치

- **Git** (GitHub에서 클론할 때)  
  - [git-scm.com](https://git-scm.com/downloads) 에서 설치. 터미널에서 `git --version` 으로 확인.
- **Python 3.10 이상**  
  - Windows: [python.org](https://www.python.org/downloads/) 에서 설치할 때 **“Add python.exe to PATH”** 꼭 체크.  
  - 설치 후 터미널에서 `python --version` 으로 확인.

---

## 2. 프로젝트 받은 뒤

### A. GitHub에서 받기 (기본)

1. 담당자에게 **저장소 초대**를 받고, GitHub에서 **Private 저장소**에 접근 가능한지 확인합니다.
2. 받을 폴더로 이동한 뒤 터미널에서 (URL은 담당자가 알려준 주소로 바꿉니다):

```bash
git clone <저장소-URL>
cd <클론된-폴더-이름>
```

3. 폴더 안에 `main_pipeline.py`, `.env` 등이 보이면 OK입니다.
4. **VS Code / Cursor** → **파일 → 폴더 열기** → 방금 클론한 **프로젝트 루트** 선택.
5. **터미널 → 새 터미널** — 현재 경로가 프로젝트 루트인지 확인합니다.

### B. ZIP / 폴더로 받기 (대안)

1. 압축이면 **풀기** (루트에 `main_pipeline.py`, `.env` 등이 보이면 OK).
2. 에디터에서 그 **프로젝트 루트**를 열고, 터미널도 루트에서 씁니다.

---

## 3. 최초 1회 — 환경 설정

터미널에 순서대로:

**Windows (PowerShell)인 경우**

```powershell
.\setup.ps1
```

실행이 막히면 한 번만 입력 후 다시 `.\setup.ps1`:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

**Mac / Linux인 경우**

```bash
chmod +x setup.sh && ./setup.sh
```

- 가상환경 `.venv` 만들어지고, 필요한 패키지·브라우저(Chromium)가 설치됩니다.
- **`.env`는 저장소/공유 폴더에 포함된 그대로 두세요.** (지우거나 임의로 수정하지 않기. 로컬만 덮어쓸 때는 `.env.local`을 쓰는 방식이면 담당자와 맞추면 됩니다.)

---

## 4. 잘 됐는지 확인

프로젝트 루트에서:

```text
python preflight.py
```

**`[OK] 환경 점검 통과`** 가 나오면 다음 단계로.

- `python` 을 못 찾는다면: VS Code에서 **Python: Select Interpreter** 로 `.venv` 안의 Python 선택 후 터미널을 다시 열어보세요.

---

## 5. 본인 담당 구간 — 터미널에 붙여 넣을 명령 (메인 파이프라인)

**프로젝트 루트**에서 아래 중 **본인 이름 한 줄만** 실행합니다.

- **`main_pipeline.py --phase 3`** 가 실제 운용용 **리뷰 수집(Phase 3)** 입니다.  
- 수집한 리뷰는 **자동으로 Supabase에 저장**됩니다. (`test_review_one_product.py`용 `--save` 같은 플래그는 **없습니다**.)

**전제:** DB에 상품(`products`)이 이미 있어야 합니다. 담당자가 **Phase 1·2**를 마친 뒤에 아래를 실행합니다. (비어 있으면 담당자에게 먼저 확인하세요.)

| 이름 | 담당 `products.id` 범위 (끝값 포함) | 복사해서 실행할 명령 |
|------|--------------------------------------|----------------------|
| **담당자** | 1 ~ 90 | `python main_pipeline.py --phase 3 --product-id-min 1 --product-id-max 90` |
| **채민** | 91 ~ 251 | `python main_pipeline.py --phase 3 --product-id-min 91 --product-id-max 251` |
| **경민** | 252 ~ 409 | `python main_pipeline.py --phase 3 --product-id-min 252 --product-id-max 409` |
| **예나** | 410 ~ 576 | `python main_pipeline.py --phase 3 --product-id-min 410 --product-id-max 576` |
| **승원** | 577 ~ 723 | `python main_pipeline.py --phase 3 --product-id-min 577 --product-id-max 723` |
| **서정** | 724 ~ 870 | `python main_pipeline.py --phase 3 --product-id-min 724 --product-id-max 870` |

- 처음 실행 시 **브라우저가 뜨면** 올리브영에 **로그인**하면 됩니다. (`login_state.json` 이 생깁니다.) 중요!!!!!!!!!!!! ★★★
- 끝나면 터미널에 **Phase 3 완료**, 성공/실패 개수·소요 시간 요약이 나옵니다.
- **같은 구간에서 일부만 실패**한 뒤, 리뷰가 비어 있는 상품만 다시 돌리려면:  
  `python main_pipeline.py --phase 3 --retry` 에 **같은 `--product-id-min` / `--product-id-max`** 를 붙이면 됩니다. (자세한 옵션은 `README.md`)
- 브라우저 창을 보면서 디버깅할 때: 명령 끝에 **`--no-headless`** 를 추가할 수 있습니다.

---

## 6. 참고 (짧게)

- **`.env`**: DB 주소·키가 들어 있는 파일입니다. **클론/공유 폴더에 이미 있으면 건드리지 않습니다.** 저장소는 Private 로만 쓰는 전제입니다.
- 이후 코드만 갱신할 때는 프로젝트 루트에서 `git pull` (ZIP으로 받은 경우는 담당자에게 새 패키지를 받습니다).
- **`.env`를 로컬에서 수정한 뒤** `git pull` 하면 충돌이 날 수 있습니다. 그럴 땐 담당자에게 맞추거나, 수정 전에 백업해 두세요.
- 같은 구간을 **두 사람이 동시에** 돌리면 중복 작업이 됩니다. **본인 행만** 실행하세요.
- 오류·로그인 문제는 **담당자**에게 알려 주세요.

더 자세한 설명은 같은 폴더의 **`README.md`** 를 보시면 됩니다.
