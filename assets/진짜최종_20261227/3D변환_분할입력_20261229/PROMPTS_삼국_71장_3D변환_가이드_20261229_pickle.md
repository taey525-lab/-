# 🗡️ 삼국 확장 모드 71장 4면 턴어라운드 → 3D 변환 프롬프트 가이드 (2026-12-29 · pickle)

> 고구려·백제·신라 최종 4면 턴어라운드 시트 **71장**을 뷰별 **1024×1024 PNG 4장**(총 284장)으로 분할하고, 장비별 맞춤 **영문 3D 변환 프롬프트**(`prompt.txt` 71개)를 붙였다. 도구는 Meshy(주력) · Tripo · Rodin · Hunyuan3D를 염두에 두었다.
>
> **2026-12-29 후속 정비(최종 업로드본 `assets/진짜최종_20261227/3D변환_분할입력_20261229/`)**: ① 고구려 23(7025) 말 몸체 100% 제거 → 고스트 마갑+깃발 4면 교체(마갑·마구 9폴더 전수 점검 결과 말 몸체는 이 1폴더뿐), ② 71개 `prompt.txt` 맨 위에 공용 문구까지 합친 `=== 복사해서 붙여넣기 (메인) ===` 블록 · 네거티브 블록 정비, ③ 루트에 `공용_프롬프트_20261229_pickle.txt` · `README_3D변환_분할입력_사용법_20261229_pickle.md` 추가.

## 0. 기준과 산출물

- **원본(읽기 전용)**: GitHub `taey525-lab/-` · 브랜치 `claude/project-thread-ry16v5` · 커밋 `bc38c8e057e1031f0865aadce4f00ed9b1199f95`
  - 고구려 `assets/진짜최종_20261227/고구려/메시용_4면_턴어라운드/` 01~23 (JPG 2048×1152 · 414f034 일괄 클린업본: 워터마크·라벨·가로선 제거, #E9E9E9)
  - 백제 `…/백제/메시용_4면_턴어라운드/` 01~18 (PNG 1344×756)
  - 신라 `…/신라/메시용_4면_턴어라운드/` 01~30 (PNG 1344×756)
  - README 17종(고구려 2 · 백제 6 · 신라 9)을 함께 읽어 장비명·재질·포함/제외 부위·특이사항을 프롬프트에 반영
  - 원격의 `견갑_4분할/` 12장(고구려 06·14 v1~v4, 백제 06 v1~v4)과 비교 확인 — 같은 견갑 쌍을 뷰별 크롭한 참고본임
- **산출물(로컬 작업본 = GitHub 업로드본)**: `downloads/samguk-3d-split-20261229/` → GitHub `taey525-lab/-` `assets/진짜최종_20261227/3D변환_분할입력_20261229/` (358파일)
  - `{국가}/{파일명_확장자제외}/` × 71 → `01_front.png` … `04_back.png` + `prompt.txt` (355파일)
  - `공용_프롬프트_20261229_pickle.txt` — 공용 필수 문구(2장/4장) · 공용 네거티브 2종 · 3/4뷰 20° 보정 한 줄 · 폴리곤 한 줄
  - `README_3D변환_분할입력_사용법_20261229_pickle.md` — 초간단 3단계 · Tripo/Meshy 팁 · 말 제거 내역 · 71폴더 체크리스트
  - 이 문서 `PROMPTS_삼국_71장_3D변환_가이드_20261229_pickle.md`
  - (로컬 전용, 업로드 제외) `_verify/report.json` — 71장 전수 실측 · `_verify/sample_grid.png` — 대표 9장 4분할 미리보기 · `_verify/barding_ghost_check_20261229.png` — 마갑·마구 9폴더 말 몸체 점검 그리드(고구려 23 전/후 비교 포함) · `_backup_horse_removed/` — 고구려 23 말 제거 전 원본 백업
- **분할 규격**: 1024×1024 PNG · 배경 `#E9E9E9` 단색 · 원본 비율 유지 · 같은 시트 4컷 동일 스케일(최대 치수 800px = 여백 11.0%) · 중앙 배치 · 가이드선(점선)·워터마크·라벨 제거 · 노이즈 정리

## 1. 파일명 규칙

| 구분 | 파일 4종 | 대상 |
|---|---|---|
| 일반 (63장) | `01_front` 정면 · `02_left34` 좌 3/4 · `03_right34` 우 3/4 · `04_back` 뒷모습 | 갑옷·투구·견갑·망토·표대·관모·호항·마구 |
| 마갑 (8장) | `01_front` 정면 · `02_left` 좌측면 · `03_right` 우측면 · `04_back` 뒷면 | 고구려 22·23 / 백제 12·13·14 / 신라 26·27·28 |

## 2. 공통 주의사항 (꼭 읽기)

### 2-1. 입력 장수 — 기본 **2장**, 마갑 8장만 **4장**
- **2장 입력(63장) = `01_front.png` + `04_back.png`** — 갑옷·투구·견갑·망토·표대·관모·호항·마구. 좌·우 3/4뷰(02·03)는 90° 측면이 아닌 **약 20° 대각선 뷰**라, 4장(정면·우·뒤·좌)으로 넣으면 3/4을 옆면으로 오인해 형태가 비틀리거나 얇게 나온다.
- **4장 입력(8장, 마갑) = `01_front` + `02_left` + `03_right` + `04_back`** — 고구려 22·23, 백제 12·13·14, 신라 26·27·28은 실제 정면·좌측면·우측면·뒷면이 있다.
- 4장을 꼭 받는 도구라면: 2장만 넣거나(대부분 1~4장 선택), 4장을 넣고 프롬프트 끝에 `"views 2 and 3 are 20-degree three-quarter diagonal views, not side views"`를 덧붙인다.
- 멀티뷰 매핑 순서는 도구마다 다를 수 있다(예: 정면→우→뒤→좌). 어느 순서든 `01_front`가 정면이다.

### 2-2. 공통 필수 키워드 / 네거티브 (모든 `prompt.txt`에 포함)
- **2026-12-29 정비 기준(각 `prompt.txt` 복붙 블록에 이미 합쳐져 1회만 들어감)**
- **2장 입력(63폴더) 공용 필수 문구**: `solid thickness, hollow armor shell only, empty interior, no human body, no mannequin, flat even lighting, unlit base color, no baked shadows, clean game-ready silhouette, crisp edges, isolated on plain light gray background.`
- **4장 입력(8폴더, 마갑·마구) 공용 필수 문구**: `solid thickness, hollow barding shell only, empty interior, no horse body, no horse head, no horse legs, no horse tail, no human body, no mannequin, flat even lighting, unlit base color, no baked shadows, clean game-ready silhouette, crisp edges, isolated on plain light gray background.`
- **공용 네거티브(2장)**: `human body, mannequin, skin, face, head, hands, baked shadows, harsh lighting, glossy blowout, text, watermark, floating debris, thin paper shell, open back holes` (+ 장비별 추가: 투구 `plume, crest…`, 견갑 `body, torso…` 등)
- **공용 네거티브(4장)**: 위 + `horse body, horse head, horse legs, horse tail, hooves, rider, saddle bags` (+ 장비별 추가: `hindquarter plate`, `armor plate` 등)
- **3/4뷰 20° 보정 한 줄**(2장 입력을 어쩔 수 없이 4장으로 넣을 때만): `views 2 and 3 are 20-degree three-quarter diagonal views, not side views`
- **폴리곤 권장 한 줄**: `원본 30K~50K(Quad 권장) → 블렌더 LOD0`

### 2-3. 비율·팔 각도 (A-포즈 60° 아님)
- 전신 몸통 시트의 팔 벌림은 **10~25°**로 Meshy 표준 A-포즈(약 60°)보다 좁다(고구려 `08`(7022) 약 25°, 신라 `02` 15~20°, `05`·`08`·`30` 10~15°, 백제 `03`·`11` 10~18° 등). → 생성 후 **Blender에서 팔 벌림·어깨 정리**(제작방침 표준 6단계 2~3단계).
- 원본 시트의 4컷은 이미 같은 스케일·같은 줄로 정렬돼 있고, 분할본도 시트 내 4컷 동일 스케일을 유지한다. 투구·관모·표대 같은 소품은 몸통 시트와 **스케일 기준을 따로** 잡는다(원본 시트의 상대 크기를 그대로 쓰지 말고 실제 비율로 피팅).

### 2-4. 특수 시트 주의 (요약 · 개별 `prompt.txt` 비고에도 있음)
- **견갑 한 쌍(다중 파츠)**: 고구려 06(7041)·14(7051), 백제 06(7090) — 한 시트에 좌·우 견갑 한 쌍(2조각)이 뷰별로 들어 있다. **3D는 견갑 한 조각만 만들고 Blender Mirror(대칭 복제) 권장.** 2장 입력(01_front + 04_back)을 쓰거나, 01_front의 한쪽 조각만 남겨 단품으로 입력.
- **2갈래 표대**: 신라 03(군주)·11(국선)·16(화랑 4~6T 공용) — 한 뷰에 표대 2갈래 + 브로치/버튼이 함께 있다. 이 분할본은 (좌+우 표대)를 한 뷰로 묶어 4장으로 나눴다.
- **신라 27(6T 반마갑) x축 겹침**: 원 시트에서 정면 오른쪽 등자끈(x≤263)과 좌측면 왼쪽 고삐 고리(x≥256)가 8px 겹친다 → **컴포넌트 단위로 뷰를 분리**하고 상대 뷰 픽셀을 배경으로 지웠다.
- **컷 간격이 좁은 마갑**: 신라 28(우측↔뒷면 5px, x≈1113) · 신라 26(10~11px) · 백제 12(4~5px) · 백제 13(4px) · 백제 14(12px) · 고구려 22(9~11px) — 전수 검증으로 4뷰 분리·잘림 0 확인.
- **고구려 23(7025) 말 몸체 제거 완료 ✅ (2026-12-29)** — 원래 말(머리·목·다리·발굽·꼬리)이 그려져 있던 유일한 시트였다. 4면 전부 말을 지우고 빈 속 고스트 마갑+깃발로 교체(1024×1024 · #E9E9E9 · 4컷 동일 스케일 최대 800px). 22(7072)와 같은 고스트 마갑 계열. 마갑·마구 9폴더 전수 점검 결과 말 몸체가 남은 폴더는 0. 검수: `_verify/barding_ghost_check_20261229.png`.
- **고구려 디테일 불일치 4장**(내용은 그대로 두고 Blender에서 통일 판단): `02`(7071) 뒷모습에만 얇은 허리띠 / `03`(7070) 귀덮개 얇은 끈↔넓은 가죽, 봉제선 1↔2줄 / `08`(7022) 정면에만 버건디 허리 매듭 리본(3/4·뒤 누락) / `17`(7036) 앞쪽 빨간 매듭이 뒷모습에도 중복.
- **고구려 01~03은 백제 1T·2T 색 변경 베이스**: 백제 1T 민병 = 고구려 `01`(7058) 진홍 색 변경 · 백제 2T 보졸 = 고구려 `02`(7071) + `03`(7070) 진홍·갈색 색 변경. 3D는 한 번만 만들고 색만 바꿔 재사용한다.
- **표대·브로치·관모·호항** 같은 소품은 투구/어깨 슬롯 파츠다 — 머리·몸통과 섞지 않는다. 백제 호항은 투구 칸 합체(`01`·`04`·`16`·`17`), 신라 호항은 몸통 일체(`05`·`18`·`19`·`24`·`25`).

### 2-5. 색·재질 아이덴티티 (프롬프트에 반영)
- **고구려**: 흑철 + 진홍(찰갑·말총·망토·비단) · 흑색 가죽·도포 · 회색 소매
- **백제**: 고색 황칠(호박금) 리벳 판갑 + 진홍 · 금사 인동당초(귀족 업그레이드)
- **신라**: 은철 + 짙은 남색 + 진홍 · 쌍소용돌이 양각·은사 당초 자수 · 높은 나팔형 호항(시위부·대장군) / 낮은 둥근 호항(보병 6T·7T)
- `금-은-금-은` 2톤 금지. 신발·장갑은 `YiGuThreeKingdoms` 기존 에셋 재활용(제작방침).

## 3. 도구별 추천 옵션

> 아래는 2026-12 기준 일반적인 UI 명칭이다. **버전에 따라 옵션 이름이 다를 수 있으니 업로드 화면에서 확인**하고, 같은 뜻의 항목을 고른다.

| 도구 | 입력 | 권장 설정 | 비고 |
|---|---|---|---|
| **Meshy** (주력) | Image to 3D → Multi-image (2장, 마갑 4장) | 최신 모델 · Topology **Triangle** · Polycount Target **8k~15k** · **PBR ON** · **Symmetry ON** · HD/Ultra 품질 | 4장 멀티뷰는 넣은 순서대로 매핑. Blender 리메시·리토폴로지 전제로 두면 된다 |
| **Tripo** | Image to 3D → Multi-view (2장, 마갑 4장) | 최신 모델 · **Quad Remesh ON** · **Symmetry ON** · Texture HD | Quad 출력이 Blender 편집에 유리 |
| **Rodin (Hyper3D)** | Multi-Image (2장, 마갑 4장) | Quality **High** · **Quad Mesh ON** · **Symmetry ON** · PBR/Texture ON | 메시 밀도가 높게 나올 수 있어 Blender Decimate 여지 |
| **Hunyuan3D** (로컬 WSL2+ROCm 또는 API) | mv (2장, 마갑 4장) | steps 30~50 · guidance 5.0~5.5 · octree 256~384 · texture 1024 | RX 9070 XT 16GB에서 ComfyUI·Hunyuan3D는 WSL2+ROCm 세팅 부담 → 2026-12-27 방침은 상용+Blender 하이브리드 |

- **공통**: 배경은 #E9E9E9 단색이라 누끼(remove background) 없이 그대로 올린다. Symmetry는 기본 ON — 비대칭 매듭·깃발이 뭉개지면 OFF로 1회 재시도.
- **생성 후 공통 후처리(제작방침 표준 6단계)**: Blender 리메시 → A-포즈(60°) 팔 벌림·어깨 정리 → 불필요 파츠(손·목·말 몸체·브로치 스터드) 제거 → `human_skeleton` Data Transfer(웨이트·버텍스 그룹) → FBX 3규칙 → 모딩 킷 `_d`·`_n` 먼저 + `use specular` 해제.

## 4. 71장 전체 표

### 고구려 (23장)

| # | 장비 (폴더 = 파일명 stem) | 부위 | 원본 | 입력 | 1024 분할 파일 4종 | 비고 |
|---|---|---|---|---|---|---|
| 01 | `01_1T_부민_삼베의복_4면` | 몸통 (삼베 의복) | 7058 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 백제 1T 민병 = 이 시트를 진홍(붉은 갈색) 계열로 색 변경해 재사용하는 베이스(백제 4T~7T README §2 재활용 원칙). 3D는 이 시트로 1회만 만들고… |
| 02 | `02_2T_3T_공용_흑색가죽갑옷_몸통_4면` | 몸통 (가죽갑옷) | 7071 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 디테일 불일치(7071): 정면·3/4뷰에는 허리띠가 없고 뒷모습(4번)에만 얇은 검은 허리띠가 하나 그려져 있다 → Blender에서 한 상태로 통일(허리띠 제거 … |
| 03 | `03_2T_3T_4T_공용_가죽고깔두건_4면` | 머리 (가죽 고깔 두건) | 7070 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 디테일 불일치(7070): 귀덮개가 정면·뒷모습(P1·P4)은 얇은 끈, 좌·우 3/4(P2·P3)은 넓은 가죽이고 봉제선이 1줄↔2줄로 다르다 → Blender에서… |
| 04 | `04_3T_4T_5T_공용_민무늬_반구형투구_4면` | 머리 (투구) | 7045 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 05 | `05_4T_5T_6T맥궁_공용_짧은찰갑_몸통_4면` | 몸통 (짧은 찰갑) | 7042 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 06 | `06_5T_6T맥궁_공용_찰갑견갑_버건디테두리_4면` | 견갑 (한 쌍) | 7041 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 한 시트에 좌·우 견갑 한 쌍(2조각)이 4뷰로 배치된 다중 파츠 → 3D는 견갑 한 조각만 만들고 Blender에서 Mirror(대칭 복제) 권장. 2장 입력(01… |
| 07 | `07_5T_6T맥궁_공용_종장판투구_무장식_4면` | 머리 (투구) | 7040 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 08 | `08_6T_7T_무장_공용_긴찰갑_몸통_4면` | 몸통 (긴 찰갑) | 7022 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 디테일 불일치(7022): 정면(P1)에만 있는 버건디 허리 매듭 리본이 좌·우 3/4·뒷모습(P2·P3·P4)에서 누락 → Blender에서 한 상태로 통일 필요. |
| 09 | `09_6T_7T_무장_공용_흑철호항_견갑_4면` | 호항 + 견갑 (어깨칸 일체) | 7023 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 10 | `10_6T_무장_상급무장_공용_종장판투구_붉은말총_4면` | 머리 (투구) | 7028 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 군주 전용 투구의 베이스: 별도 시트가 없으므로 이 7028에서 붉은 말총을 제거하고 날개/관식 파츠를 얹어 Blender로 군주 투구를 제작한다(고구려 README… |
| 11 | `11_7T_개마무사_붉은양귀날개_투구_4면` | 머리 (투구) | 7024 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 12 | `12_4T_경당수련병_도포_속가죽_몸통_4면` | 몸통 (도포 + 속 가죽) | 7055 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 13(7052)과 구분: 12는 속 가죽(4T 전용, 가슴 가죽 미늘 + 붉은 끈 매듭 있음), 13은 속 철갑(5~7T 공용, 붉은 끈 없음). |
| 13 | `13_5T_7T_경당_조의선인_도포_속철갑_몸통_4면` | 몸통 (도포 + 속 철갑) | 7052 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 12(7055)와 구분: 13은 속 철갑(가슴 철제 미늘, 붉은 끈 없음) 5T~7T 공용. |
| 14 | `14_6T_7T_경당_조의선인_흑철견갑_4면` | 견갑 (한 쌍) | 7051 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 한 시트에 견갑 한 쌍(2조각) → 3D는 한 조각만 만들고 Blender에서 Mirror 권장. |
| 15 | `15_7T_조의선인_호랑이_반면갑_4면` | 얼굴 (호랑이 반면갑) | 7048 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 16 | `16_상급무장_군주_붉은비단_긴찰갑_몸통_4면` | 몸통 (긴 찰갑) | 7035 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 17 | `17_상급무장_붉은비단_호항_견갑_4면` | 호항 + 견갑 (어깨칸 일체) | 7036 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 디테일 불일치(7036): 앞쪽 빨간 매듭 끈이 뒷모습(P4)에도 중복으로 그려져 있다 → Blender에서 한쪽만 남기도록 정리. |
| 18 | `18_군주_붉은비단_호항_견갑_진홍망토_4면` | 호항 + 견갑 + 진홍 망토 일체 | 7050 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 19 | `19_모사_갑주_몸통_4면` | 몸통 (갑주) | 7062 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 20 | `20_모사_절풍관모_4면` | 머리 (절풍 관모) | 7061 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 백제 모사 관모 = 이 고구려 20(7061)을 그대로 재활용한다(백제 전용 관모 신규 제작 없음, 2026-12-29 확인). |
| 21 | `21_마구_경마구_안장_4면` | 마구 (안장·굴레·고삐) | 7073 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 22 | `22_마갑_개마반마갑_4면` | 마갑 (개마 반마갑) | 7072 | 4장 | 01_front.png, 02_left.png, 03_right.png, 04_back.png | ⚠ 4장 입력 추천(01_front · 02_left · 03_right · 04_back): 실제 정면·좌측면·우측면·뒷면이 있는 마갑 시트. |
| 23 | `23_마갑_개마마갑_슬림깃발_4면` | 마갑(고스트) + 깃발 | 7025 | 4장 | 01_front.png, 02_left.png, 03_right.png, 04_back.png | ✅ 말 몸체 제거 완료(2026-12-29): 말(머리·목·다리·발굽·꼬리) 100% 제거 → 빈 속 고스트 마갑+깃발 4면 교체. 22(7072)와 같은 고스트 계열. |

### 백제 (18장)

| # | 장비 (폴더 = 파일명 stem) | 부위 | 원본 | 입력 | 1024 분할 파일 4종 | 비고 |
|---|---|---|---|---|---|---|
| 01 | `01_백제군주_투구호항합체_4면_pickle` | 머리 (투구 + 호항 합체) | 7080 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 호항이 투구 칸에 합체된 파츠 → 몸통(03)에는 호항이 없으니 다른 병종 몸통과 섞지 말 것. |
| 02 | `02_백제군주_견갑진홍망토_4면_pickle` | 견갑 + 진홍 망토 일체 | 7080 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 03 | `03_백제군주_황칠판갑몸통_4면_pickle` | 몸통 (황칠 판갑) | 7080 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 4T~7T 일반 병종(17병종) 공통 몸통으로 100% 그대로 재활용한다(15~18 README §2). |
| 04 | `04_백제대장군_숙위병_챙투구호항말총_4면_pickle` | 머리 (챙 투구 + 호항 + 말총) | 7085 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 7T 숙위병 = 04 + 05 + 03 + 06 그대로(04에 진홍 말총 포함). 대장군·무장도 04 투구를 계속 공용한다. |
| 05 | `05_백제대장군_숙위병_견갑진홍반망토_4면_pickle` | 견갑 + 진홍 반망토 | 7085 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 06 | `06_백제_황칠판갑견갑_단독_4면_pickle` | 견갑 (한 쌍) | 7090 | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 한 시트에 황칠 판갑 견갑 한 쌍(2조각) → 3D는 한 조각만 만들고 Blender에서 Mirror 권장. 5T~7T 전원 공용(4T 제외). |
| 07 | `07_백제대장군_금끈진홍반망토_업그레이드_4면_pickle` | 견갑칸 (반망토) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 대장군 전용 B안. 군주 풀망토의 약 78% 길이. 브로치 2개와 반망토만 단독. |
| 08 | `08_백제모사_갑옷몸통_업그레이드_4면_pickle` | 몸통 (모사 갑옷몸통) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 백제 모사 전용. 관모는 고구려 20(7061) 재활용. 요패·수술 0. |
| 09 | `09_백제귀족_대장군무장_인동당초양각흉갑_4면_pickle` | 몸통 (인동당초 양각 흉갑) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 앞은 통판 양각, 뒤는 가로 리벳 분할 등판 — 이질감을 확인하고 그대로 확정(2026-12-29 사용자 확인). |
| 10 | `10_백제3T_공용둥근투구_4면_pickle` | 머리 (둥근투구) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 3T 단갑방패병·척후기병·쇠뇌수 공용. 11 몸통과 별개 파츠로 조합(투구에 호항 없음). |
| 11 | `11_백제3T_공용황칠흉갑몸통_4면_pickle` | 몸통 (흉갑 몸통) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 3T 공용. 팔 벌림 10~18° → Blender에서 팔 벌림 조정. |
| 12 | `12_백제_황칠통마갑_4면_pickle` | 마갑 (황칠 통마갑) | — | 4장 | 01_front.png, 02_left.png, 03_right.png, 04_back.png | ⚠ 4장 입력 추천(01_front · 02_left · 03_right · 04_back): 실제 정면·좌측면·우측면·뒷면이 있는 마갑 시트. 말 몸체 0(고스트). |
| 13 | `13_백제_황칠반마갑_4면_pickle` | 마갑 (황칠 반마갑) | — | 4장 | 01_front.png, 02_left.png, 03_right.png, 04_back.png | ⚠ 4장 입력 추천. 말 몸체 0. 후구 철제 갑옷 0 — 엉덩이는 가는 가죽 끈만 남는다. |
| 14 | `14_백제_안장만_심장형행엽_4면_pickle` | 마구 (안장만 · 심장형 행엽) | — | 4장 | 01_front.png, 02_left.png, 03_right.png, 04_back.png | ⚠ 4장 입력 추천. 철제 마갑 0 — 마구 단품. |
| 15 | `15_백제4T5T_공용챙투구_4면_pickle` | 머리 (챙 투구) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 4T 5병종·5T 5병종 공용 챙 투구(호항 없음 — 5T는 18을 따로 얹는다). |
| 16 | `16_백제6T_챙투구높은호항_4면_pickle` | 머리 (챙 투구 + 높은 호항) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 6T 4병종 공용(일체형). 4번 뒷모습 밑단이 정면보다 약 32px 높음(원본 비율 그대로). |
| 17 | `17_백제7T_높은투구높은호항_4면_pickle` | 머리 (높은 투구 + 높은 호항) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 7T 싸울아비·황칠철기 공용. 말총·망토·견갑 없음. 4번 뒷모습 패널은 세로 1.0531배 확대로 밑단을 맞춘 후처리본. |
| 18 | `18_백제5T_낮은목깃호항_4면_pickle` | 목 (호항 단품) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 5T 5병종 공용 호항 단품(투구·견갑·몸통 없음). 15 챙 투구와 별개 파츠로 조합. |

### 신라 (30장)

| # | 장비 (폴더 = 파일명 stem) | 부위 | 원본 | 입력 | 1024 분할 파일 4종 | 비고 |
|---|---|---|---|---|---|---|
| 01 | `01_신라군주_투구_4면_pickle` | 머리 (투구) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 02 | `02_신라군주_갑옷견갑일체_4면_pickle` | 몸통 + 견갑 일체 | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 방법 A: 갑옷+견갑 일체(02) + 어깨칸은 2갈래 표대(03). 팔 각도 15~20° → Blender에서 팔 벌림 조정. |
| 03 | `03_신라군주_2갈래표대_4면_pickle` | 견갑칸 (2갈래 표대) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 한 시트에 한 뷰당 표대 2갈래 + 브로치 2개가 함께 있다 → 4분할은 (좌+우 표대)를 한 뷰로 묶어 4장. |
| 04 | `04_신라대장군_투구_4면_pickle` | 머리 (투구) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 무장(노망토) = 이 04 투구 + 05 갑옷일체 그대로 재활용(허리 진홍 수술 2개는 Blender에서 지우거나 둬도 무방). |
| 05 | `05_신라대장군_갑옷견갑호항일체_4면_pickle` | 몸통 + 견갑 + 호항 일체 | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 방법 A. 팔 각도 10~15° → Blender에서 팔 벌림 조정. |
| 06 | `06_신라대장군_남색망토_원톤_4면_pickle` | 견갑칸 (남색 망토) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 용도 분리(2026-12-29): 06은 7T 시위부·7T 장창당 전용 일반병종 공용 남색 망토(대장군은 29 업그레이드). |
| 07 | `07_신라모사_절풍관모_4면_pickle` | 머리 (절풍 관모) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 신라 전용 관모(짙은 남색 직물 + 은회색 트림). 고구려 20(7061)과 톤이 달라 별도 제작. |
| 08 | `08_신라모사_갑옷몸통_4면_pickle` | 몸통 (갑옷몸통) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 용도 분리(2026-12-29): 08은 4T 상급 낭도생 전용(모사는 30 업그레이드). |
| 09 | `09_신라국선_조우관_4면_pickle` | 머리 (조우관) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 투구 슬롯 소품 → 몸통 시트(10)와 스케일 기준을 별도로 잡는다. |
| 10 | `10_신라국선_갑옷견갑일체_4면_pickle` | 몸통 + 견갑 일체 | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 방법 A. 팔 각도 16~17° → Blender에서 팔 벌림 조정 권장. |
| 11 | `11_신라국선_2갈래표대_원톤_4면_pickle` | 견갑칸 (2갈래 표대) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 한 시트에 한 뷰당 표대 2갈래 + 브로치 2개 → (좌+우 표대)를 한 뷰로 묶어 4분할. |
| 12 | `12_화랑3T4T_남색머리띠_4면_pickle` | 머리 (남색 머리띠) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 3T 궁술 낭도생·4T 상급 낭도생 공용. 머리띠만(머리카락·얼굴·목 없음). |
| 13 | `13_화랑3T_가죽흉갑몸통_4면_pickle` | 몸통 (가죽 흉갑 몸통) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 3T 궁술 낭도생 전용. 가죽 흉갑(철판 아님). 팔 각도 10~15° → Blender에서 팔 벌림 조정. |
| 14 | `14_화랑5T_은철찰갑대퇴갑몸통_4면_pickle` | 몸통 (은철 찰갑 대퇴갑 몸통) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 5T 남도 전용. 견갑 없음(민어깨). |
| 15 | `15_화랑6T_갑옷견갑일체_4면_pickle` | 몸통 + 견갑 일체 | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 16 | `16_화랑4T5T6T_짧은2갈래표대_원톤_4면_pickle` | 견갑칸 (짧은 2갈래 표대) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 한 시트에 한 뷰당 표대 2갈래 + 버튼이 함께 있다 → (좌+우 표대)를 한 뷰로 묶어 4분할. |
| 17 | `17_시위부6T7T_공용투구_4면_pickle` | 머리 (투구) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 6T·7T 시위부 공용. 4T~7T 보병·장창당 투구로 17 그대로 재활용(전용 뾰족 핀 투구는 따로 만들지 않음). |
| 18 | `18_시위부6T_민무늬갑옷호항일체_4면_pickle` | 몸통 + 견갑 + 호항 일체 (바지형) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 6T 시위부(노망토). 팔 벌림 틈 13~19px로 형제 시트(22~27px)보다 좁다 → Blender에서 팔 벌림 미세조정 여지. |
| 19 | `19_시위부7T_쌍소용돌이갑옷호항일체_4면_pickle` | 몸통 + 견갑 + 호항 일체 (바지형) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 7T 시위부. 어깨칸에 06(남색 망토)을 얹으면 반망토 착용 상태. |
| 20 | `20_보병3T_둥근철모_4면_pickle` | 머리 (둥근 철모) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 3T 일반 보병 전용. 4T~7T 투구는 17 공용. |
| 21 | `21_보병3T_민판흉갑몸통_자락수정_4면_pickle` | 몸통 (민판 흉갑 몸통 · 바지형) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 자락수정판(허리띠·남색 상의 자락·차콜 바지 3단 분리). v1(02_보병3T_민판흉갑몸통)은 저장소·이 분할본에 없다. |
| 22 | `22_보병4T_서당몸통_4면_pickle` | 몸통 (바지형) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 23 | `23_보병5T_금성몸통_4면_pickle` | 몸통 (바지형) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 24 | `24_보병6T_월성창병몸통_4면_pickle` | 몸통 (바지형) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 25 | `25_보병7T_장창당몸통_4면_pickle` | 몸통 (바지형 · 노망토) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | — |
| 26 | `26_신라5T_경마구_4면_pickle` | 마구 (경마구) | — | 4장 | 01_front.png, 02_left.png, 03_right.png, 04_back.png | ⚠ 4장 입력 추천(01_front · 02_left · 03_right · 04_back): 실제 정면·좌측면·우측면·뒷면. 말 몸체 0. |
| 27 | `27_신라6T_반마갑_4면_pickle` | 마갑 (반마갑) | — | 4장 | 01_front.png, 02_left.png, 03_right.png, 04_back.png | ⚠ 4장 입력 추천. 말 몸체 0. 가슴갑은 민무늬(쌍소용돌이 없음). |
| 28 | `28_신라7T_전면마갑_4면_pickle` | 마갑 (전면 마갑) | — | 4장 | 01_front.png, 02_left.png, 03_right.png, 04_back.png | ⚠ 4장 입력 추천. 말 몸체 0. 우측면↔뒷면 컷 간격 5px(가장 좁음, 분할 기준 x≈1113). |
| 29 | `29_신라대장군_은사자수망토_원톤_4면_pickle` | 견갑칸 (은사자수 망토) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 대장군 전용 업그레이드(06 망토는 7T 시위부·장창당 전용으로 분리). |
| 30 | `30_신라모사_갑옷몸통_업그레이드_4면_pickle` | 몸통 (갑옷몸통 업그레이드) | — | 2장 | 01_front.png, 02_left34.png, 03_right34.png, 04_back.png | ⚠ 모사 전용 업그레이드. 쌍소용돌이는 대장군과 같은 문양. 팔 각도 10~15° → Blender에서 팔 벌림 조정 권장. |

## 5. 복사용 영문 프롬프트 71개

> ⚠ 아래 §5는 초기 원문 프롬프트 기록이다. **실제 복붙용**(장비 설명 + 공용 필수 문구 + 공용 네거티브가 합쳐져 1회씩 들어간 최종본)은 각 폴더의 `prompt.txt` 맨 위 `=== 복사해서 붙여넣기 (메인) ===` / `(네거티브)` 블록을 쓴다. (공용 문구 2종은 §2-2, 루트 `공용_프롬프트_20261229_pickle.txt`)

### 고구려

#### 고구려 01 — 1T 부민 삼베의복 (7058) · 몸통 (삼베 의복) · 2장 입력

```text
Goguryeo commoner's unarmored outfit: a loose coarse gray-brown hemp cross-collar tunic with wide sleeves and a plain dark cloth sash knotted at the waist, over baggy dark charcoal hemp trousers; rough undyed weave, no armor, no helmet, no weapon. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `helmet, armor plate`
- 백제 1T 민병 = 이 시트를 진홍(붉은 갈색) 계열로 색 변경해 재사용하는 베이스(백제 4T~7T README §2 재활용 원칙). 3D는 이 시트로 1회만 만들고 색을 바꿔 쓴다.
- 팔 벌림 10~21°(A-포즈 60° 아님) → Blender에서 팔 벌림 보정 공통 과제.

#### 고구려 02 — 2T·3T 공용 흑색 가죽갑옷 몸통 (7071) · 몸통 (가죽갑옷) · 2장 입력

```text
Goguryeo 2T–3T shared black leather cuirass vest: a sleeveless dark greenish-black hard leather vest with three dark-red knotted loop fastenings down the center front, dark-red whip-stitched leather edging along the neck, armholes and hem, and a horizontal waist seam with red piping; worn over a charcoal-gray long-sleeved cloth tunic and loose black trousers. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- ⚠ 디테일 불일치(7071): 정면·3/4뷰에는 허리띠가 없고 뒷모습(4번)에만 얇은 검은 허리띠가 하나 그려져 있다 → Blender에서 한 상태로 통일(허리띠 제거 또는 추가) 필요.
- 백제 2T 보졸 = 이 시트(02) + 고구려 03 두건을 진홍·갈색 계열로 색 변경해 재사용.

#### 고구려 03 — 2T·3T·4T 공용 가죽 고깔 두건 (7070) · 머리 (가죽 고깔 두건) · 2장 입력

```text
Goguryeo leather pointed hood-cap: a dark brown-black weathered leather conical cap with a soft pointed peak, a stitched center seam, a wide folded brow band, and two hanging dark leather ear and cheek flaps; empty dark interior. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `metal, iron rim`
- ⚠ 디테일 불일치(7070): 귀덮개가 정면·뒷모습(P1·P4)은 얇은 끈, 좌·우 3/4(P2·P3)은 넓은 가죽이고 봉제선이 1줄↔2줄로 다르다 → Blender에서 하나로 통일 필요.
- 백제 2T 보졸 두건 = 색 변경(진홍·갈색) 재사용.

#### 고구려 04 — 3T·4T·5T 공용 민무늬 반구형 투구 (7045) · 머리 (투구) · 2장 입력

```text
Goguryeo plain hemispherical iron helmet: a dark oxidized iron dome with a flat riveted brow band (a single row of iron rivets) and a small top button finial, two curved cheek guards hanging at the sides and a neck guard at the back; plain undecorated weathered dark iron with light rust patina; empty dark interior. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `plume, crest, horn, brim`

#### 고구려 05 — 4T·5T·6T맥궁 공용 짧은 찰갑 몸통 (7042) · 몸통 (짧은 찰갑) · 2장 입력

```text
Goguryeo short iron lamellar cuirass: a sleeveless hip-length vest of rows of small dark iron vertical lamellae laced with dark red cord, dark red leather binding along the neck, armholes, hem and center opening with red toggle loops down the chest, and small lamellar shoulder straps; tied at the waist with a wide crimson cloth sash bow; worn over a charcoal-gray long-sleeved tunic and baggy dark trousers. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```

#### 고구려 06 — 5T·6T맥궁 공용 찰갑 견갑 (버건디 테두리) (7041) · 견갑 (한 쌍) · 2장 입력

```text
Goguryeo iron lamellar shoulder guards (one mirrored pair shown side by side): two curved pauldrons made of small dark iron lamellae laced with dark red cord, edged with burgundy-red leather trim; hollow shells, empty interior. solid thickness, hollow armor shell only, empty interior, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `body, torso, arms, shoulder straps`
- ⚠ 한 시트에 좌·우 견갑 한 쌍(2조각)이 4뷰로 배치된 다중 파츠 → 3D는 견갑 한 조각만 만들고 Blender에서 Mirror(대칭 복제) 권장. 2장 입력(01_front + 04_back)을 쓰거나, 01_front의 한쪽 조각만 남겨 단품으로 입력.
- 원격 견갑_4분할/의 v1~v4(06_고구려찰갑견갑)는 같은 쌍을 뷰별로 크롭한 참고본이다.

#### 고구려 07 — 5T·6T맥궁 공용 종장판투구 (무장식) (7040) · 머리 (투구) · 2장 입력

```text
Goguryeo steel lamellar-band helmet: a tall egg-shaped dark iron helmet built of vertical riveted iron bands, a zigzag riveted brow plate over an arched brow opening, riveted cheek guards faced with two rows of red-laced lamellar slots, and a three-tier lamellar neck guard at the back; no plume, no crest, no decoration; empty dark interior. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `plume, crest, horn, brim`

#### 고구려 08 — 6T·7T 무장 공용 긴 찰갑 몸통 (7022) · 몸통 (긴 찰갑) · 2장 입력

```text
Goguryeo long iron lamellar cuirass: a knee-length sleeveless vest of stacked rows of small dark iron lamellae laced with dark red cord (the lower part forms two split skirt panels), dark red leather binding along all edges, red toggle lacing down the chest and a wide crimson cloth sash tied at the waist; worn over a charcoal-gray long-sleeved tunic, baggy black trousers and black boots. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- ⚠ 디테일 불일치(7022): 정면(P1)에만 있는 버건디 허리 매듭 리본이 좌·우 3/4·뒷모습(P2·P3·P4)에서 누락 → Blender에서 한 상태로 통일 필요.
- 팔 각도 약 25°(A-포즈 60°보다 좁음) → Blender에서 팔 벌림 조정.

#### 고구려 09 — 6T·7T 무장 공용 흑철 호항 + 견갑 (7023) · 호항 + 견갑 (어깨칸 일체) · 2장 입력

```text
Goguryeo black iron gorget with shoulder guards: a tall flared cylindrical iron neck guard (vertical riveted plates, dark red trim at the front opening) sitting on a wide curved lamellar collar that spreads over the shoulders, and a pair of long curved iron lamellar shoulder guards hanging down on each side (rows of dark iron lamellae laced with dark red cord, dark red leather edging); hollow shell, empty interior. solid thickness, hollow armor shell only, open ring shape with empty dark interior, no neck, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `helmet, plume, chest plate`

#### 고구려 10 — 6T 무장·상급무장 공용 종장판투구 (붉은 말총) (7028) · 머리 (투구) · 2장 입력

```text
Goguryeo iron helmet with red horsehair plume: a tall rounded helmet of vertical riveted iron bands with an arched riveted brow band, riveted cheek guards and a neck guard, topped by a cylindrical plume socket holding a long trailing dark crimson-red horsehair plume; empty dark interior. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 군주 전용 투구의 베이스: 별도 시트가 없으므로 이 7028에서 붉은 말총을 제거하고 날개/관식 파츠를 얹어 Blender로 군주 투구를 제작한다(고구려 README §3).

#### 고구려 11 — 7T 개마무사 붉은 양귀날개 투구 (7024) · 머리 (투구) · 2장 입력

```text
Goguryeo 7T heavy cavalry helmet with red wing crest: a dark iron riveted dome helmet (vertical riveted bands, arched brow plate, riveted cheek guards) with a cylindrical top socket carrying a tall trailing crimson-red horsehair plume, and a pair of large upright red-painted curved wing-shaped crest plates mounted at the sides of the helmet, burgundy red with riveted dark rims; empty dark interior. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```

#### 고구려 12 — 4T 경당수련병 도포 + 속 가죽 몸통 (7055) · 몸통 (도포 + 속 가죽) · 2장 입력

```text
Goguryeo 4T student warrior robe with hidden leather armor: a long black cross-collar robe with wide sleeves to the knees, a black cloth sash tied at the waist with thin red piping, and a V-shaped chest opening showing a small panel of dark gray-brown leather scale armor laced with red cords and a red bow; dark trousers below. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- ⚠ 13(7052)과 구분: 12는 속 가죽(4T 전용, 가슴 가죽 미늘 + 붉은 끈 매듭 있음), 13은 속 철갑(5~7T 공용, 붉은 끈 없음).

#### 고구려 13 — 5T~7T 경당·조의선인 도포 + 속 철갑 몸통 (7052) · 몸통 (도포 + 속 철갑) · 2장 입력

```text
Goguryeo 5T–7T scholar-warrior robe with hidden iron armor: a long black cross-collar robe with wide sleeves to the knees, a black sash with thin red border at the waist, and a V-shaped chest opening showing a panel of small iron lamellae laced with dark red cord (no red bow); dark trousers below. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- ⚠ 12(7055)와 구분: 13은 속 철갑(가슴 철제 미늘, 붉은 끈 없음) 5T~7T 공용.

#### 고구려 14 — 6T·7T 경당 조의선인 흑철 견갑 (7051) · 견갑 (한 쌍) · 2장 입력

```text
Goguryeo black iron shoulder guards (one mirrored pair shown side by side): two curved pauldrons made of small dark iron lamellae laced with dark red cord, with dark red leather edging; hollow shells, empty interior. solid thickness, hollow armor shell only, empty interior, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `body, torso, arms, shoulder straps`
- ⚠ 한 시트에 견갑 한 쌍(2조각) → 3D는 한 조각만 만들고 Blender에서 Mirror 권장.
- 원격 견갑_4분할/의 v1~v4(14_고구려흑철견갑)는 같은 쌍을 뷰별로 크롭한 참고본이다.

#### 고구려 15 — 7T 조의선인 호랑이 반면갑 (7048) · 얼굴 (호랑이 반면갑) · 2장 입력

```text
Goguryeo tiger half-mask: a dark cast-iron lower-face mask modelled as a snarling tiger's muzzle with sculpted brow ridges, nose, fangs and teeth around a cut-out mouth, dark brown-black iron with worn bronze patina, and a leather head strap with a small buckle; hollow mask shell, empty inside. solid thickness, hollow mask shell only, empty inside, no face, no head, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `eyes, skin, helmet`

#### 고구려 16 — 상급무장·군주 붉은 비단 긴 찰갑 몸통 (7035) · 몸통 (긴 찰갑) · 2장 입력

```text
Goguryeo noble's long lamellar cuirass with red silk: a knee-length sleeveless cuirass of small dark iron lamellae laced with red cord, upper chest panels of crimson silk brocade with dense gold floral roundel patterns, crimson cloth sash tied at the waist with a bow, red toggle lacing down the chest and split skirt panels edged in red leather; charcoal-gray long sleeves and dark trousers. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```

#### 고구려 17 — 상급무장 붉은 비단 호항 + 견갑 (7036) · 호항 + 견갑 (어깨칸 일체) · 2장 입력

```text
Goguryeo noble's red silk gorget with shoulder guards: a tall flared iron gorget collar on a wide curved lamellar collar trimmed with crimson silk brocade and red cord, a red cord knot hanging at the front center, and a pair of long lamellar shoulder guards edged in red with crimson silk borders; hollow shell, empty interior. solid thickness, hollow armor shell only, open ring shape with empty dark interior, no neck, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `helmet, plume, chest plate, cloak`
- ⚠ 디테일 불일치(7036): 앞쪽 빨간 매듭 끈이 뒷모습(P4)에도 중복으로 그려져 있다 → Blender에서 한쪽만 남기도록 정리.

#### 고구려 18 — 군주 붉은 비단 호항 + 견갑 + 진홍 망토 (7050) · 호항 + 견갑 + 진홍 망토 일체 · 2장 입력

```text
Goguryeo king's crimson cloak with gorget and shoulder guards: a full-length deep crimson wool cloak gathered at the shoulders with two round gold rosette brooches, over a tall flared iron gorget and a wide lamellar collar with crimson silk brocade trim, plus a pair of lamellar shoulder guards with crimson silk borders; tied at the front with a red cord knot; long cape reaching the calves. solid thickness, hollow armor shell only, open ring shape with empty dark interior, no neck, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `helmet, plume, chest plate`

#### 고구려 19 — 모사 갑주 몸통 (7062) · 몸통 (갑주) · 2장 입력

```text
Goguryeo royal adviser's lamellar armor over a long robe: a sleeveless knee-length cuirass of dark iron lamellae laced with red cord (split skirt panels), dark red leather binding, red toggle lacing on the chest and a wide crimson sash with a bow; worn over a long black robe with a red inner collar band, wide black sleeves and black trousers. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```

#### 고구려 20 — 모사 절풍 관모 (7061) · 머리 (절풍 관모) · 2장 입력

```text
Goguryeo scholar's jeolpung hat: a black fabric conical hat with a rounded peak, a center seam, a wide stitched brow band and two tall brown-gray pheasant-like feathers stuck upright at each side; empty dark interior. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `metal, iron rim, hair`
- 백제 모사 관모 = 이 고구려 20(7061)을 그대로 재활용한다(백제 전용 관모 신규 제작 없음, 2026-12-29 확인).
- 신라 모사 07은 남색 직물+은회색 트림으로 별도 제작된 다른 모자 — 섞지 말 것.

#### 고구려 21 — 마구 경마구 안장 (7073) · 마구 (안장·굴레·고삐) · 2장 입력

```text
Goguryeo light horse tack: a dark brown leather saddle with raised pommel and cantle, stirrups, a wide girth strap and a large dark red padded saddle cloth, plus a leather bridle with cheek and nose straps, bit rings and reins; empty tack, no horse. solid thickness, hollow leather shell only, no horse, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `horse body, saddle blanket pattern, rider`

#### 고구려 22 — 마갑 개마 반마갑 (7072) · 마갑 (개마 반마갑) · 4장 입력

```text
Goguryeo half barding (ghost armor, no horse body): a polished steel horse-face chanfron with two round eye holes, a small conical top boss and riveted border; a lamellar neck guard of silver steel scales laced with dark red cord; a large lamellar chest and breast plate with red leather edging and buckled straps; a dark brown leather saddle with a dark red diamond-quilted pad, stirrups and leather girth; empty hollow interior. solid thickness, hollow armor shell only, no horse body, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `horse body, horse head, legs, tail, rider`
- 4장 입력 추천(01_front · 02_left · 03_right · 04_back): 실제 정면·좌측면·우측면·뒷면이 있는 마갑 시트.
- 말 몸체 없이 마갑만 담긴 고스트 시트(23도 2026-12-29 말 제거로 같은 고스트 계열이 됨).

#### 고구려 23 — 마갑 개마마갑 슬림 깃발 (7025) · 마갑(고스트) + 깃발 · 4장 입력

```text
Goguryeo 7T full heavy horse barding (ghost armor, no horse body) with a slim black pennant: a steel chanfron with two round empty eye holes, a conical top boss and a riveted rim; a multi-tier lamellar crinet neck guard over the neck; a large lamellar chest plate and layered lamellar flank and crupper plates laced with dark red cord and edged in red leather; a brown leather saddle with a dark crimson diamond-quilted pad and stirrups; a tall slender black flag-pole rising from the saddle carrying a narrow black three-tailed pennant edged in dark red; empty hollow interior. solid thickness, hollow barding shell only, empty interior, no horse body, no horse head, no horse legs, no horse tail, no human body, no mannequin, flat even lighting, unlit base color, no baked shadows, clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 네거티브(공용 4장): `human body, mannequin, skin, face, head, hands, horse body, horse head, horse legs, horse tail, hooves, rider, saddle bags, baked shadows, harsh lighting, glossy blowout, text, watermark, floating debris, thin paper shell, open back holes`
- ✅ 말 몸체 제거 완료(2026-12-29): 말(머리·목·다리·꼬리·몸통·눈알)을 100% 지우고 빈 속 고스트 마갑+깃발 4면으로 교체. 22(7072)와 같은 고스트 마갑 계열.
- 4장 입력 추천(01_front · 02_left · 03_right · 04_back): 실제 정면·좌측면·우측면·뒷면.

### 백제

#### 백제 01 — 백제 군주 투구 + 호항 합체 (7080) · 머리 (투구 + 호항 합체) · 2장 입력

```text
Baekje king's helmet with attached gorget: a glossy yellow-lacquered (ochre-gold) riveted helmet with vertical fluted lobes, rivet rows and a teardrop-shaped top finial, riveted cheek guards, and an attached high multi-tier yellow-lacquered riveted gorget flaring out to the shoulders; dark empty hollow interior. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `plume, crest, brim, chest plate`
- 호항이 투구 칸에 합체된 파츠 → 몸통(03)에는 호항이 없으니 다른 병종 몸통과 섞지 말 것.
- 팔 각도·마네킹 없음. 원본 7080(3단 세로 시트를 행별 분할한 것).

#### 백제 02 — 백제 군주 견갑 + 진홍 망토 (7080) · 견갑 + 진홍 망토 일체 · 2장 입력

```text
Baekje king's shoulder guards with crimson cloak: a mirrored pair of four-tier yellow-lacquered riveted pauldrons edged in crimson, two round gold brooches and one horizontal chest cord at the front, and a long deep crimson cloak with a gold-thread embroidered border and gold honeysuckle scrollwork along the back hem. solid thickness, hollow armor shell only, empty interior, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `body, torso, helmet, chest plate`

#### 백제 03 — 백제 군주 황칠 판갑 몸통 (7080) · 몸통 (황칠 판갑) · 2장 입력

```text
Baekje king's yellow-lacquered plate cuirass: a glossy ochre-gold lacquered riveted breastplate with a plain lacquered backplate, round shoulder discs, a waist sash knot, split plate tassets around the waist, long crimson sleeves and crimson trousers. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 4T~7T 일반 병종(17병종) 공통 몸통으로 100% 그대로 재활용한다(15~18 README §2).
- 팔 각도 10~15°(A-포즈 60° 아님) → Blender에서 팔 벌림 조정.

#### 백제 04 — 백제 대장군·숙위병 챙 투구 + 호항 + 말총 (7085) · 머리 (챙 투구 + 호항 + 말총) · 2장 입력

```text
Baekje general's brimmed helmet with gorget and red horsehair plume: a glossy yellow-lacquered riveted dome helmet with a wide round brim, a small onion-shaped finial, a tall multi-tier lacquered riveted gorget fused below the brim, and a full crimson-red horsehair plume on top; hollow interior. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 7T 숙위병 = 04 + 05 + 03 + 06 그대로(04에 진홍 말총 포함). 대장군·무장도 04 투구를 계속 공용한다.

#### 백제 05 — 백제 대장군·숙위병 견갑 + 진홍 반망토 (7085) · 견갑 + 진홍 반망토 · 2장 입력

```text
Baekje 7T guard's shoulder guards with crimson half-cloak: yellow-lacquered riveted pauldrons with round yellow-lacquered brooches, and a plain deep crimson half-length cloak with no gold cord and no gold embroidery. solid thickness, hollow armor shell only, empty interior, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `body, torso, torso armor, helmet`

#### 백제 06 — 백제 황칠 판갑 견갑 단독 (7090) · 견갑 (한 쌍) · 2장 입력

```text
Baekje yellow-lacquered pauldrons (one mirrored pair shown side by side): two curved shoulder guards of stacked yellow-lacquered riveted plates with rounded edges and glossy ochre-gold lacquer. solid thickness, hollow armor shell only, empty interior, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `body, torso, arms, shoulder straps`
- ⚠ 한 시트에 황칠 판갑 견갑 한 쌍(2조각) → 3D는 한 조각만 만들고 Blender에서 Mirror 권장. 5T~7T 전원 공용(4T 제외).
- 원격 견갑_4분할/의 v1~v4(06_백제황칠견갑)는 같은 쌍을 뷰별로 크롭한 참고본이다. 원래 2048×1152였던 시트를 1344×756으로 규격 통일한 것이 이 원본이다.

#### 백제 07 — 백제 대장군 금끈 진홍 반망토 업그레이드 (—) · 견갑칸 (반망토) · 2장 입력

```text
Baekje general's upgraded crimson half-cloak: a deep crimson half-length cloak (knee to thigh length) finished the same crimson on both faces, edged with a thin braided gold cord around the neck, down both front edges and along the back side edges, with a band of gold-thread honeysuckle scroll embroidery along the bottom hem and two round carved yellow-lacquered rosette brooches at the shoulders. solid thickness, hollow cloth shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `body, torso, armor plate, helmet`
- 대장군 전용 B안. 군주 풀망토의 약 78% 길이. 브로치 2개와 반망토만 단독.

#### 백제 08 — 백제 모사 갑옷몸통 업그레이드 (—) · 몸통 (모사 갑옷몸통) · 2장 입력

```text
Baekje royal adviser's upgraded robe and cuirass: a dark crimson silk cross-collar robe with wide sleeves and a long pleated skirt, trimmed with gold-thread honeysuckle scroll borders on both lapels, the back collar, sleeve ends, hem and the front overlap band; over it a yellow-lacquered riveted breastplate and backplate, two shoulder straps with small metal buckles, a double brown leather belt, brown leather bracers and dark leather boots. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 백제 모사 전용. 관모는 고구려 20(7061) 재활용. 요패·수술 0.
- 11(3T 공용 황칠 흉갑 몸통)과 구분: 11은 금사 인동당초 테두리 없음(3T 일반병종 전용).

#### 백제 09 — 백제 귀족 대장군·무장 인동당초 양각 흉갑 (—) · 몸통 (인동당초 양각 흉갑) · 2장 입력

```text
Baekje general/warrior bold relief cuirass: a dark yellow-lacquered breastplate with a central vertical ridge and bold symmetrical raised honeysuckle scroll relief on the front and both three-quarter sides, a plain riveted horizontal-plate backplate, multi-tier riveted pauldrons fused at the shoulders, a lacquered fauld and split front and back tassets ending above the knee, a gold-buckled double leather belt, crimson silk sleeves and skirt with gold-thread honeysuckle borders, yellow-lacquered and brown leather bracers and leather boots. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 앞은 통판 양각, 뒤는 가로 리벳 분할 등판 — 이질감을 확인하고 그대로 확정(2026-12-29 사용자 확인).

#### 백제 10 — 백제 3T 공용 황칠 둥근투구 (—) · 머리 (둥근투구) · 2장 입력

```text
Baekje 3T shared rounded helmet: a glossy yellow-lacquered hemispherical riveted dome with a small onion-shaped finial on a short stem, broad riveted reinforcing strips at the front and back center, a riveted lower rim band, a horizontal circular face opening with a slightly flared rolled rim, and two thin dark-brown leather chin straps inside; no brim, no plume, no gorget. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `plume, crest, brim, neck guard`
- 3T 단갑방패병·척후기병·쇠뇌수 공용. 11 몸통과 별개 파츠로 조합(투구에 호항 없음).

#### 백제 11 — 백제 3T 공용 황칠 흉갑 몸통 (—) · 몸통 (흉갑 몸통) · 2장 입력

```text
Baekje 3T shared yellow-lacquered cuirass outfit: a plain crimson cross-collar robe (no embroidery, no gold trim) with crossed collar ties and a long pleated skirt; a yellow-lacquered riveted breastplate and backplate connected with leather shoulder straps; a double brown leather waist belt with a square buckle; brown leather bracers on both arms and dark leather mid-calf boots. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 3T 공용. 팔 벌림 10~18° → Blender에서 팔 벌림 조정.
- 08(모사 업그레이드)과 구분: 11은 금사 인동당초 없음(일반병종 전용).

#### 백제 12 — 백제 황칠 통마갑 (전신 마갑) (—) · 마갑 (황칠 통마갑) · 4장 입력

```text
Baekje yellow-lacquered full horse barding (ghost armor, no horse body): a glossy yellow-lacquered riveted chanfron with crimson trim and empty eye and ear holes, a six-tier yellow-lacquered neck guard with crimson lining, fully plated chest, flank and crupper of small rectangular yellow-lacquered lamellar scales with crimson padded cloth hem, a yellow-lacquered saddle with high pommel and cantle, crimson saddle pad, stirrups and a brown leather bridle and reins; empty hollow interior. solid thickness, hollow armor shell only, no horse body, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `horse body, horse head, legs, tail, rider`
- 4장 입력 추천(01_front · 02_left · 03_right · 04_back): 실제 정면·좌측면·우측면·뒷면이 있는 마갑 시트. 말 몸체 0(고스트).
- 원 시트 컷 간격이 4 / 46 / 5px로 매우 좁다(분할 시 기준 x≈218·1125).

#### 백제 13 — 백제 황칠 반마갑 (부분 마갑) (—) · 마갑 (황칠 반마갑) · 4장 입력

```text
Baekje yellow-lacquered half barding (ghost armor, no horse body): a glossy yellow-lacquered riveted chanfron with round empty eye holes, a forehead boss and crimson trim; a seven to eight tier yellow-lacquered neck guard with a crimson arch at the bottom; square yellow-lacquered riveted lamellar chest and flank plates with a central ridge and crimson padded hem; a yellow-lacquered and leather saddle with crimson pad, stirrups and girth; bridle and reins; thin leather crupper straps with small metal rings and buckles; no hindquarter armor. solid thickness, hollow armor shell only, no horse body, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `horse body, horse head, legs, tail, rider, hindquarter plate`
- 4장 입력 추천. 말 몸체 0. 후구 철제 갑옷 0 — 엉덩이는 가는 가죽 끈만 남는다.

#### 백제 14 — 백제 안장만 심장형 행엽 (기승 마구) (—) · 마구 (안장만 · 심장형 행엽) · 4장 입력

```text
Baekje saddle with heart-shaped pendants (ghost tack, no horse body): a brown leather saddle with golden yellow-lacquered pommel horns and cantle, a pale beige diamond-quilted saddle pad, iron stirrups and a buckled girth, several golden heart-shaped pendants hanging on the breast collar, a leather crupper with rings and buckles, and a leather bridle with bit rings and reins; no armor plates. solid thickness, hollow leather shell only, no horse, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `horse body, horse head, rider, armor plate`
- 4장 입력 추천. 철제 마갑 0 — 마구 단품.
- 좌·우 측면은 거의 정확한 거울상(뒤쪽 엉덩이 가죽끈 아치만 우측면이 약 4% 넓음).

#### 백제 15 — 백제 4T·5T 공용 챙 투구 (—) · 머리 (챙 투구) · 2장 입력

```text
Baekje 4T–5T shared brimmed helmet: a glossy yellow-lacquered hemispherical riveted dome with vertical rivet strips front and back, a riveted lower band, a wide circular brim spread all around and slightly angled down, a small onion-shaped finial, riveted brass-toned cheek and neck guard plates below the brim, and a dark brown leather chin strap with a knot and two loose ends; no gorget, no plume. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `plume, crest, neck guard, horsehair`
- 4T 5병종·5T 5병종 공용 챙 투구(호항 없음 — 5T는 18을 따로 얹는다).

#### 백제 16 — 백제 6T 챙 투구 + 높은 호항 (—) · 머리 (챙 투구 + 높은 호항) · 2장 입력

```text
Baekje 6T brimmed helmet with fused high gorget: a glossy yellow-lacquered riveted brimmed dome helmet (wide brim, onion finial, vertical rivet strips and riveted lower band) with a tall five-tier yellow-lacquered riveted gorget rising from below the brim to cover mouth, nose and cheeks and flaring out to enclose the neck, crimson cloth piping at the top and bottom rims; no plume, no chin strap. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `plume, crest, horsehair`
- 6T 4병종 공용(일체형). 4번 뒷모습 밑단이 정면보다 약 32px 높음(원본 비율 그대로).

#### 백제 17 — 백제 7T 높은 투구 + 높은 호항 (—) · 머리 (높은 투구 + 높은 호항) · 2장 입력

```text
Baekje 7T high helmet with fused high gorget: a brimless tall pointed egg-shaped yellow-lacquered dome helmet with a slender spike finial, a wavy-edged brow plate, gold-trimmed crimson-bordered decorative cheek plates with a floral motif, a smooth back with a vertical rivet strip and crimson cloth band, and a tall five-tier yellow-lacquered riveted gorget covering mouth, chin and neck and flaring to shoulder width with crimson piping. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `brim, plume, crest, horsehair`
- 7T 싸울아비·황칠철기 공용. 말총·망토·견갑 없음. 4번 뒷모습 패널은 세로 1.0531배 확대로 밑단을 맞춘 후처리본.

#### 백제 18 — 백제 5T 낮은 목깃 호항 (—) · 목 (호항 단품) · 2장 입력

```text
Baekje 5T low gorget (neck guard, single part): a short low three-tier dark yellow-lacquered riveted gorget forming a flared truncated cone ring, each tier with one row of brass dome rivets, crimson cloth piping on the top rim and the bottom rim, open at both ends, empty dark interior. solid thickness, hollow armor shell only, open ring shape with empty dark interior, no neck, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `helmet, head, chest plate`
- 5T 5병종 공용 호항 단품(투구·견갑·몸통 없음). 15 챙 투구와 별개 파츠로 조합.

### 신라

#### 신라 01 — 신라 군주 투구 (—) · 머리 (투구) · 2장 입력

```text
Silla king's helmet: a silver-iron lamellar-band helmet with vertical fluted riveted bands, a curved brow trim, cheek guards, a conical top socket and a full crimson horsehair plume flowing down; empty dark interior. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```

#### 신라 02 — 신라 군주 갑옷 + 견갑 일체 (—) · 몸통 + 견갑 일체 · 2장 입력

```text
Silla king's armor with integrated shoulder guards: a silver-iron breastplate with an engraved pair of twin swirl motifs on the front and a plain silver-iron backplate, a gold-thread honeysuckle embroidered collar band, pointed crimson-and-gold embroidered wing-shaped shoulder plates with silver-iron lamellar pauldrons fused at the shoulders, gold embroidered suspender straps, a silver-iron square-plate belt with two crimson tassels at the front, split silver-iron lamellar skirt plates, a long crimson robe and a long pleated skirt to the ankles. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 방법 A: 갑옷+견갑 일체(02) + 어깨칸은 2갈래 표대(03). 팔 각도 15~20° → Blender에서 팔 벌림 조정.

#### 신라 03 — 신라 군주 2갈래 표대 (—) · 견갑칸 (2갈래 표대) · 2장 입력

```text
Silla king's twin ribbon shoulder tassels: two long split ribbons of crimson silk with gold-thread embroidery, dark navy lining and pointed ends with gold honeysuckle scroll embroidery, attached to two small round silver-gold brooches. solid thickness, cloth ribbons and brooches only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `body, torso, armor plate, helmet`
- ⚠ 한 시트에 한 뷰당 표대 2갈래 + 브로치 2개가 함께 있다 → 4분할은 (좌+우 표대)를 한 뷰로 묶어 4장.
- 견갑칸 전용 파츠. 견갑이 아니라 어깨 슬롯에 얹는 표대(망토)다.

#### 신라 04 — 신라 대장군 투구 (—) · 머리 (투구) · 2장 입력

```text
Silla general's helmet: a silver-iron riveted dome helmet with a central raised ridge, curved brow arch trim, rows of dome rivets, cheek guards edged in red-brown leather, a horizontal riveted band at the back, a conical top socket and a full crimson horsehair plume; empty dark interior. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 무장(노망토) = 이 04 투구 + 05 갑옷일체 그대로 재활용(허리 진홍 수술 2개는 Blender에서 지우거나 둬도 무방).

#### 신라 05 — 신라 대장군 갑옷 + 견갑 + 호항 일체 (—) · 몸통 + 견갑 + 호항 일체 · 2장 입력

```text
Silla general's armor with integrated shoulder guards and gorget: a tall flared trumpet-shaped silver-iron gorget with red leather trim, rivets and a dark empty interior, a rounded riveted neck guard, round three-tier silver-iron lamellar pauldrons with red edging fused at the shoulders, a silver-iron twin-swirl breastplate and plain backplate with a central vertical row of rivets, a square-patterned belt with two crimson tassels, split silver-iron plate skirt to above the knee, long navy sleeves and baggy navy trousers. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `helmet, plume, cloak`
- 방법 A. 팔 각도 10~15° → Blender에서 팔 벌림 조정.
- 브로치 스터드 잔여: 정면·3/4 견갑 끈 윗모서리에 작은 원형 금색 스터드 2개(약 13px) — 금 리벳처럼 보이는 수준.

#### 신라 06 — 신라 대장군 남색 망토 원톤 (—) · 견갑칸 (남색 망토) · 2장 입력

```text
Silla navy cloak (solid navy on both faces): a long dark navy cloak hanging to below the knee, gathered at the shoulders by two round silver-gilt ornamental brooches, open at the front. solid thickness, hollow cloth shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `body, torso, armor plate, helmet`
- 용도 분리(2026-12-29): 06은 7T 시위부·7T 장창당 전용 일반병종 공용 남색 망토(대장군은 29 업그레이드).

#### 신라 07 — 신라 모사 절풍 관모 (—) · 머리 (절풍 관모) · 2장 입력

```text
Silla adviser's jeolpung hat: a dark navy woven fabric conical hat with silver-gray trim bands (center vertical band, arched brow band with a small knot, a lower band with piping) and two brown-gray feathers fixed upright on both sides; empty dark interior. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `metal, iron rim, hair`
- 신라 전용 관모(짙은 남색 직물 + 은회색 트림). 고구려 20(7061)과 톤이 달라 별도 제작.

#### 신라 08 — 신라 모사 갑옷몸통 (—) · 몸통 (갑옷몸통) · 2장 입력

```text
Silla adviser's armor body: a crossed-collar coat with silver-thread honeysuckle embroidery, silver-embroidered suspender straps with brown-red edging, a plain silver-iron breastplate and backplate with brown-red leather trim and round silver rivets, a short silver-iron fauld below the waist, a dark leather belt with a silver square plate and buckle at the front, long dark navy sleeves and a long dark navy pleated skirt to the ankle. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 용도 분리(2026-12-29): 08은 4T 상급 낭도생 전용(모사는 30 업그레이드).
- 팔 각도 10~15° → Blender에서 팔 벌림 조정 권장.

#### 신라 09 — 신라 국선 조우관 (—) · 머리 (조우관) · 2장 입력

```text
Silla gukseon's small crow-feather cap: a small black-iron pointed cap with silver-gray trim (center vertical strip and curved side ribs), a lower band with a reddish-brown bottom edge and side fixing plates, and two long brown feathers sweeping outward on each side. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `hair, topknot, forehead`
- 투구 슬롯 소품 → 몸통 시트(10)와 스케일 기준을 별도로 잡는다.
- 파생: 5T 상투관 = 09에서 깃털 제거, 6T 짧은 조우관 = 09에서 깃털 길이 축소(Blender).

#### 신라 10 — 신라 국선 갑옷 + 견갑 일체 (—) · 몸통 + 견갑 일체 · 2장 입력

```text
Silla gukseon's armor with integrated shoulder guards: a crossed V collar with silver-thread honeysuckle embroidery and shoulder straps, silver-embroidered honeysuckle wing shoulder plates with four-tier silver-iron lamellar pauldrons fused at the shoulders, a silver-iron twin-swirl breastplate and plain backplate with red-brown trim and rivets, a belt with square-patterned plate, silver square buckle and two crimson tassels, split two-part five-tier silver-iron lamellar thigh guards with a central opening showing the navy skirt, long dark navy sleeves and a long dark navy pleated skirt. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 방법 A. 팔 각도 16~17° → Blender에서 팔 벌림 조정 권장.
- 6T 기마 화랑 공용 재활용 시: 정면 흉갑의 쌍소용돌이를 지우고 민무늬 은철로 다듬어 쓴다(Blender).

#### 신라 11 — 신라 국선 2갈래 표대 원톤 (—) · 견갑칸 (2갈래 표대) · 2장 입력

```text
Silla gukseon's twin ribbon shoulder tassels (solid navy on both faces): two long dark navy split ribbons with a subtle damask wave pattern and pointed diagonal ends carrying silver-thread honeysuckle embroidery, attached to two small round silver-gilt rosette brooches. solid thickness, cloth ribbons and brooches only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `body, torso, armor plate, helmet`
- ⚠ 한 시트에 한 뷰당 표대 2갈래 + 브로치 2개 → (좌+우 표대)를 한 뷰로 묶어 4분할.
- 겉면·안감 모두 짙은 남색 원톤(사용자 요청으로 재편집).

#### 신라 12 — 화랑 3T·4T 남색 머리띠 (—) · 머리 (남색 머리띠) · 2장 입력

```text
Silla hwarang headband: a dark navy cloth headband (hemp weave with wrinkles and thin stitched top and bottom edges) forming an empty ring, plain at the front and knotted at the back center with a flat loop and two short tails. solid thickness, cloth ribbons and brooches only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `body, hair, head, helmet`
- 3T 궁술 낭도생·4T 상급 낭도생 공용. 머리띠만(머리카락·얼굴·목 없음).

#### 신라 13 — 화랑 3T 가죽 흉갑 몸통 (—) · 몸통 (가죽 흉갑 몸통) · 2장 입력

```text
Silla 3T hwarang leather cuirass body: a dark navy crossed-collar robe with a silver-white swirl-pattern band, a dark brown-black hardened leather breastplate and backplate with brown leather edging, stitching, leather shoulder straps and side tabs, a dark leather belt with a square metal buckle, long dark navy sleeves and a long dark navy pleated skirt with a front overlap slit. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 3T 궁술 낭도생 전용. 가죽 흉갑(철판 아님). 팔 각도 10~15° → Blender에서 팔 벌림 조정.

#### 신라 14 — 화랑 5T 은철 찰갑 대퇴갑 몸통 (—) · 몸통 (은철 찰갑 대퇴갑 몸통) · 2장 입력

```text
Silla 5T hwarang body with silver-iron lamellar thigh guards: a dark navy crossed-collar robe, a plain silver-iron breastplate and backplate with brown-red trim, rivets and shoulder straps, a square-buckled belt, split two-part five-tier silver-iron lamellar thigh guards with a central opening showing the navy skirt, long dark navy sleeves and a long navy pleated skirt; bare shoulders with no pauldrons. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `pauldrons, shoulder guards`
- 5T 남도 전용. 견갑 없음(민어깨).

#### 신라 15 — 화랑 6T 갑옷 + 견갑 일체 (—) · 몸통 + 견갑 일체 · 2장 입력

```text
Silla 6T hwarang armor with integrated shoulder guards: a dark navy crossed collar with silver-thread honeysuckle embroidery, silver-embroidered honeysuckle wing shoulder plates with silver-iron lamellar pauldrons fused at the shoulders, a plain silver-iron breastplate and backplate, a belt, split two-part five-tier silver-iron lamellar thigh guards, long dark navy sleeves and a long navy pleated skirt. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```

#### 신라 16 — 화랑 4T·5T·6T 공용 짧은 2갈래 표대 원톤 (—) · 견갑칸 (짧은 2갈래 표대) · 2장 입력

```text
Silla hwarang short twin ribbon shoulder tassels (solid navy on both faces): two short split ribbons of plain matte navy hemp fabric with straight-cut ends, attached to small plain round matte-silver buttons. solid thickness, cloth ribbons and brooches only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `body, torso, armor plate, helmet`
- ⚠ 한 시트에 한 뷰당 표대 2갈래 + 버튼이 함께 있다 → (좌+우 표대)를 한 뷰로 묶어 4분할.
- 4T·5T·6T 공용, 국선 표대(11)의 약 69% 길이. 뒷면은 천이 접혀 버튼이 가려진다. 블렌더 피팅 시 좌우 간격을 살짝 벌려 배치 권장.

#### 신라 17 — 시위부 6T·7T 공용 투구 (—) · 머리 (투구) · 2장 입력

```text
Silla 6T/7T guard helmet: a mid-tone steel pointed helmet with a conical top, a central ridge front and back, riveted dome plates, a riveted brow band, an arched heart-shaped brow cut at the front, cheek guards with red-brown leather trim and a three-tier iron neck guard at the back; empty dark interior. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 6T·7T 시위부 공용. 4T~7T 보병·장창당 투구로 17 그대로 재활용(전용 뾰족 핀 투구는 따로 만들지 않음).

#### 신라 18 — 시위부 6T 민무늬 갑옷 + 호항 일체 (—) · 몸통 + 견갑 + 호항 일체 (바지형) · 2장 입력

```text
Silla 6T guard armor with gorget (trouser type): a tall flared iron gorget with red leather trim and rivets, three-tier round riveted silver-iron pauldrons fused at the shoulders, a plain silver-iron breastplate and backplate with a central vertical row of rivets, a square silver-plated leather belt, split front and back two-part riveted iron thigh guards to mid-shin, dark navy sleeves with riveted iron bracers, dark navy baggy trousers and dark brown leather boots. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `helmet, plume, cloak`
- 6T 시위부(노망토). 팔 벌림 틈 13~19px로 형제 시트(22~27px)보다 좁다 → Blender에서 팔 벌림 미세조정 여지.

#### 신라 19 — 시위부 7T 쌍소용돌이 갑옷 + 호항 일체 (—) · 몸통 + 견갑 + 호항 일체 (바지형) · 2장 입력

```text
Silla 7T guard armor with gorget (trouser type, no cloak): same tall flared iron gorget, three-tier pauldrons, square silver-plated leather belt, two-part thigh guards, iron bracers, navy baggy trousers and boots as 6T, but with a symmetrical raised twin-swirl motif on the silver-iron breastplate front and both three-quarter sides and a plain silver-iron backplate; no cloak, no brooches. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `helmet, plume, cloak`
- 7T 시위부. 어깨칸에 06(남색 망토)을 얹으면 반망토 착용 상태.

#### 신라 20 — 보병 3T 둥근 철모 (—) · 머리 (둥근 철모) · 2장 입력

```text
Silla 3T infantry round iron helmet: a plain dark bronze-iron hemispherical helmet with a thin flared rolled rim and three small rivets near the rim; no cheek guards, no brim, no ridge, no plume; empty dark interior. solid thickness, hollow armor shell only, empty dark interior, no head, no face, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `plume, crest, brim, cheek guards, neck guard`
- 3T 일반 보병 전용. 4T~7T 투구는 17 공용.

#### 신라 21 — 보병 3T 민판 흉갑 몸통 (자락수정) (—) · 몸통 (민판 흉갑 몸통 · 바지형) · 2장 입력

```text
Silla 3T infantry plain plate cuirass outfit: a short plain silver-iron breastplate with two columns of brass rivets on a central band and riveted trim at the neckline, armholes and hem, a plain backplate with side leather straps and buckles, a simple brown leather belt with a plain square bronze buckle, a dark navy tunic hem hanging over the hips with a front slit, slate-charcoal gray baggy hemp trousers, dark navy crossed V-collar sleeves, iron bracers with two leather straps and dark brown-black leather boots. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `pauldrons, gorget, thigh guards, swirl motif`
- 자락수정판(허리띠·남색 상의 자락·차콜 바지 3단 분리). v1(02_보병3T_민판흉갑몸통)은 저장소·이 분할본에 없다.

#### 신라 22 — 보병 4T 서당 몸통 (—) · 몸통 (바지형) · 2장 입력

```text
Silla 4T infantry body: a plain silver-iron breastplate with a central pair of rivet columns and riveted trim at the neck, armholes and shoulder straps, a plain backplate with edge rivets only, a dark leather belt with a square silver plate and buckle and brown leather piping, split front and back two-part riveted iron thigh guards (four rows each, red-brown leather edging, navy cloth hem between), dark navy sleeves and baggy trousers, riveted iron bracers and dark leather boots; no pauldrons, no gorget. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `pauldrons, gorget, swirl motif`

#### 신라 23 — 보병 5T 금성 몸통 (—) · 몸통 (바지형) · 2장 입력

```text
Silla 5T infantry body: the same plain silver-iron breastplate and backplate, belt, two-part four-row thigh guards, navy sleeves, baggy trousers, bracers and boots as 4T, plus round riveted lamellar pauldrons fused at the shoulders (three to four rows with a cap, red-brown leather edging, brown leather shoulder straps with buckles at the collar sides); no gorget, no swirl motif. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `gorget, swirl motif`

#### 신라 24 — 보병 6T 월성 창병 몸통 (—) · 몸통 (바지형) · 2장 입력

```text
Silla 6T infantry body: a plain silver-iron breastplate and backplate with integrated round riveted pauldrons (four to five horizontal rows), a belt with a square metal buckle at the front and a double riveted band at the back, two-part five-row thigh guards, navy sleeves, baggy trousers, bracers and boots, plus a low round iron gorget of fan-shaped segmented plates with radial rows of rivets and crimson leather trim around the neck; plain plate, no swirl motif. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `swirl motif, tall trumpet gorget`

#### 신라 25 — 보병 7T 장창당 몸통 (—) · 몸통 (바지형 · 노망토) · 2장 입력

```text
Silla 7T long-spear guard body (trouser type, no cloak): a silver-iron breastplate with a symmetrical pair of raised twin-swirl motifs at the center of the chest on the front and both three-quarter sides, a central vertical silver-iron band with two rivet columns and red-brown leather trim, a low round iron gorget, integrated round riveted silver-iron pauldrons (four to five rows, brass rivets), a plain backplate, a square silver-plated leather belt, two-part riveted iron thigh guards (five rows each), navy sleeves, baggy trousers, iron bracers with red-brown leather straps and dark leather boots; no cloak. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `cloak, cape, brooch, shoulder tap`

#### 신라 26 — 신라 5T 경마구 (마구 단품) (—) · 마구 (경마구) · 4장 입력

```text
Silla 5T light horse tack (no armor, no horse): a dark brown leather saddle with raised pommel and round cantle, double girth straps, iron stirrups, a wide buckled leather girth, a dark navy diamond-quilted saddle pad with red-brown leather edging, a leather breast collar with buckles and rings, a thin leather crupper strap over the hindquarters, reins with buckles and rings, and a leather bridle with brow band, cheek strap, nose strap and bit rings. solid thickness, hollow leather shell only, no horse, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `horse body, horse head, rider, armor plate`
- 4장 입력 추천(01_front · 02_left · 03_right · 04_back): 실제 정면·좌측면·우측면·뒷면. 말 몸체 0.
- 원 시트 컷 간격: 정면↔좌측면 11~12px, 우측면↔뒷면 10~11px로 좁다(분할 시 주의).

#### 신라 27 — 신라 6T 반마갑 (—) · 마갑 (반마갑) · 4장 입력

```text
Silla 6T half barding (ghost armor, no horse body): a silver-iron chanfron with red-brown leather trim, rivets and empty eye holes; a multi-tier iron neck guard of seven to eight overlapping plates with red-brown edging and navy quilted lining; a plain silver-iron riveted breastplate with red-brown edging and navy padded hem; rear flank plates of riveted iron; a dark brown leather saddle, stirrups, breast collar and reins with a navy diamond-quilted saddle pad; no hindquarter armor. solid thickness, hollow armor shell only, no horse body, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `horse body, horse head, legs, tail, rider, hindquarter armor, swirl motif`
- 4장 입력 추천. 말 몸체 0. 가슴갑은 민무늬(쌍소용돌이 없음).
- ⚠ 원 시트는 정면 오른쪽 등자끈(x≤263)과 좌측면 왼쪽 고삐 고리(x≥256)가 x축에서 8px 겹친다 → 이 분할본은 컴포넌트 단위로 뷰를 분리하고 겹침 픽셀(상대 뷰)을 배경으로 제거했다.

#### 신라 28 — 신라 7T 전면마갑 (—) · 마갑 (전면 마갑) · 4장 입력

```text
Silla 7T full barding (ghost armor, no horse body): the 6T chanfron, multi-tier neck guard, leather saddle, navy quilted pad, stirrups and reins, plus a silver-iron breastplate with a raised twin-swirl motif at the chest center, riveted flank plates, and a full hindquarter armor of riveted iron plates with a curved top plate, rectangular riveted plates and a navy quilted skirt. solid thickness, hollow armor shell only, no horse body, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `horse body, horse head, legs, tail, rider`
- 4장 입력 추천. 말 몸체 0. 우측면↔뒷면 컷 간격 5px(가장 좁음, 분할 기준 x≈1113).

#### 신라 29 — 신라 대장군 은사자수 망토 원톤 (—) · 견갑칸 (은사자수 망토) · 2장 입력

```text
Silla general's silver-embroidered navy cloak (solid navy on both faces): a long dark navy cloak to below the knee with a closed silver-thread honeysuckle and peony embroidery border forming a frame from the neck yoke down both front edges and side edges to the bottom hem, and two silver-gilt rosette brooches at the shoulders. solid thickness, hollow cloth shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 추가 네거티브: `body, torso, armor plate, helmet`
- 대장군 전용 업그레이드(06 망토는 7T 시위부·장창당 전용으로 분리).

#### 신라 30 — 신라 모사 갑옷몸통 업그레이드 (—) · 몸통 (갑옷몸통 업그레이드) · 2장 입력

```text
Silla adviser's upgraded armor body: a dark navy crossed-collar robe with silver-thread honeysuckle embroidery along the collar, back collar, sleeve ends and the entire skirt hem, and a silver-iron breastplate with a symmetrical raised twin-swirl motif on the front and both three-quarter sides (plain backplate), silver-embroidered suspenders, a dark leather belt with silver square plate and buckle, a short silver-iron fauld, long navy sleeves and a long navy pleated skirt. solid thickness, hollow armor shell only, no human body, no mannequin. flat even lighting, unlit base color, no baked shadows. clean game-ready silhouette, crisp edges, isolated on plain light gray background.
```
- 모사 전용 업그레이드. 쌍소용돌이는 대장군과 같은 문양. 팔 각도 10~15° → Blender에서 팔 벌림 조정 권장.

## 6. 미러 · 블렌더 변형 메모 (재활용·파생 — 새로 만들지 않는다)

### 6-1. Mirror(좌우 대칭 복제) 권장
- **견갑 한 쌍 시트 3장**: 고구려 06(7041 찰갑 견갑)·고구려 14(7051 흑철 견갑)·백제 06(7090 황칠 판갑 견갑) → 한 조각만 3D 생성 후 Blender Mirror. 01_front의 한쪽 조각만 단품으로 입력해도 된다.
- **좌우 대칭 파츠**: 고구려 11(7024) 붉은 양귀날개(한쪽 생성 후 Mirror) · 투구 귀덮개·볼가리개 · 망토 브로치 2개 · 신라 조우관 깃털 2개 · 표대 2갈래(신라 03·11·16) · 백제 07 브로치 2개 · 고구려 18 로제트 브로치 2개.

### 6-2. 블렌더 파생 (기존 생성물을 고쳐서 쓴다)
- **고구려**
  - **군주 전용 투구**(별도 시트 없음): `10`(7028)에서 붉은 말총을 제거하고 날개/관식 파츠를 얹어 제작. 군주 나머지 = 몸통 `16` + 호항·견갑·진홍 망토 `18`.
  - **백제 1T 민병** = 고구려 `01`(7058) 진홍 색 변경 / **백제 2T 보졸** = 고구려 `02`(7071) + `03`(7070) 진홍·갈색 색 변경.
- **백제**
  - 4T~7T 일반 17병종 몸통 = `03` **그대로**, 견갑(5T~7T) = `06` **그대로** (4T는 견갑 없음).
  - 7T 숙위병 = `04` + `05` + `03` + `06` **그대로** (`04`에 진홍 말총 포함 → 15~18 미사용).
  - 대장군 = `04` + `09` + `07` / 무장 = `04` + `09` (노망토) / 모사 = 고구려 `20`(7061) 관모 + `08` / 군주 = `01`+`02`+`03`.
  - 3T 3병종(단갑방패병·척후기병·쇠뇌수) = `10` + `11` / 황칠 마갑·마구 = `12`·`13`·`14`.
- **신라**
  - **무장(노망토)** = 대장군 `04` + `05` 그대로 재활용(차이: 망토 없음·브로치 없음·허리 진홍 수술 2개 없음 → 수술은 Blender에서 지우거나 둬도 됨).
  - **7T 장창당** = `04` + `05` 재활용 + 망토는 `06`(남색 원톤). **7T 시위부 반망토** = `06`. **4T 상급 낭도생 몸통** = `08`.
  - **6T 기마 화랑** = `10`에서 정면 흉갑의 쌍소용돌이를 지워 민무늬 은철로. **5T 상투관** = `09`에서 깃털 제거. **6T 짧은 조우관** = `09`에서 깃털 길이 축소.
  - **4T~7T 보병·장창당 투구** = `17` 그대로(전용 뾰족 핀 투구는 별도 제작 안 함). **3T 투구** = `20`.
  - 신라 `16`(화랑 4~6T 공용 짧은 2갈래 표대)은 국선 `11`(표대)의 약 69% 길이 — 별도 시트로 제작됨.
  - 신라 `06`·`08`·`29`·`30` 용도 분리(2026-12-29): `06`=7T 시위부·7T 장창당 일반 공용 망토, `08`=4T 상급 낭도생 몸통, `29`=대장군 업그레이드 망토, `30`=모사 업그레이드 몸통.
- **공통(3국)**: 신발·장갑은 `YiGuThreeKingdoms` 기존 에셋 재활용. 100% 똑같은 단품은 다시 만들지 않는다.

## 7. 분할 특수 처리 · 전수 검증 결과

- 견갑 한 쌍(다중 파츠) 4분할: 고구려 06([[0,1],[2],[3],[4,5]] 6→4그룹) · 고구려 14 · 백제 06 (8조각→4쌍)
- 2갈래 표대(한 뷰당 표대 2조각) 4분할: 신라 03 · 신라 11 · 신라 16 (8조각→4그룹)
- x축 외곽선 겹침(8px) → 컴포넌트 단위 분리·겹침 픽셀 제거: 신라 27
- 컷 간격 5~13px 좁은 시트 수동 기준 확인: 신라 28(5px, x≈1114) · 신라 26(10~11px) · 백제 12(4~5px) · 백제 13(4px) · 백제 14(12px) · 고구려 22(9~11px)
- 얇은 수평 정렬선(점선) 자동 검출·제거: 백제 07~14(8장) · 신라 30장 전부, 고구려는 414f034 클린업본이라 0줄
- 마갑 8장 파일명 02_left/03_right 사용: 고구려 22·23, 백제 12·13·14, 신라 26·27·28

| 검증 항목 | 결과 |
|---|---|
| 분할 성공 | **71/71장** · PNG **284장**(디스크 284장) · prompt.txt **71개** |
| 국가별 | 고구려 23장/92 PNG · 백제 18장/72 PNG · 신라 30장/120 PNG |
| 캔버스 1024×1024 | 284장 전부 OK (불량 0) |
| 잘린 가장자리(캔버스 테두리 8px 비배경 접촉) | **0건** (테두리 비배경 PNG 0장) |
| 옆 컷 조각 혼입 | **0px** (0건) |
| 컷 경계 잘림 | 절단선 위 콘텐츠 **0px** · 골짜기 콘텐츠 **0px** · 크롭이 컷을 넘은 경우 0건 (불량 컷 0) |
| 4컷 동일 스케일 | 불량 0장 (시트 내 4컷 스케일 편차 < 0.004) |
| 원본 비율 유지 | 비율(1% 초과) 불량 0장 · 실측 콘텐츠가 배치 사각형과 안 맞는 컷 0장 |

- 전수 실측 원본: `_verify/report.json` (71장 각각 원본 크기·패널 bbox·출력 콘텐츠 bbox·컷 좌표·잘림/혼입 px·특이사항).
- 미리보기: `_verify/sample_grid.png` (고구려 01·06·23 / 백제 01·06·12 / 신라 03·10·27). ※ 고구려 23은 말 제거 전 분할본 기준.
- 말 몸체 점검 그리드: `_verify/barding_ghost_check_20261229.png` (마갑·마구 9폴더×4뷰 + 고구려 23 말 제거 전/후 비교).

### 7-1. 고구려 23 말 제거 교체 검수 (2026-12-29)
- 교체 4장 실측: `01_front.png` 1024×1024 · 콘텐츠 345×799 · 여백 최소 112px / `02_left.png` 708×797 · 113px / `03_right.png` 687×798 · 112px / `04_back.png` 342×793 · 115px — **4컷 동일 배율 1.3468 · 최대 치수 800px 기준**
- 배경: 4장 모두 모서리 `#E9E9E9`(233,233,233) 단색 · 테두리 8px 비배경 0px · 워터마크·그림자·가이드선 0
- 남은 말 신체: 0 (머리·목·다리·발굽·꼬리 전부 제거, 빈 속 고스트 마갑+깃발만)
- 원본 백업(로컬): `_backup_horse_removed/고구려/23_마갑_개마마갑_슬림깃발_4면/`
- prompt.txt 71개 정비 검증: 공용 필수 문구 2장(63폴더)/4장(8폴더) 각 1회 포함 · 복사 블록 71/71 · `with horse body` 잔존 0 · 네거티브 공용+장비별 추가 71/71 · 입력 권장 파일/폴리곤 권장 한 줄 71/71

