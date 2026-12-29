# 🗡️ 삼국 확장 모드 · 3D 변환 분할입력 세트 사용법 (2026-12-29 · pickle)

> 삼국 71장 4면 턴어라운드를 3D 변환기(Tripo AI · Meshy · Rodin · Hunyuan3D)에 **바로 넣는 분할 입력 세트**로 정비한 최종본.
> **사진 넣고 → 프롬프트 복붙 → 끝.**
>
> - 71폴더 × (1024×1024 PNG 4장 + `prompt.txt` 1개) = **284 PNG + 71 prompt.txt = 355파일**
> - 최상위 문서 3개 포함 **총 358파일** (`공용_프롬프트_20261229_pickle.txt`, 이 README, `PROMPTS_삼국_71장_3D변환_가이드_20261229_pickle.md`)
> - 마갑·마구 9폴더 전수 점검 → **말 몸체 0** (고구려 23 말 제거·교체 완료 ✅)

---

## 1. 초간단 3단계

1. **사진 넣기** — 장비 폴더에서 아래 장수만큼 PNG를 올린다(배경 #E9E9E9 단색 그대로, 누끼 필요 없음).
   - **2장 입력 (63폴더)**: `01_front.png` + `04_back.png`
   - **4장 입력 (8폴더: 고구려 22·23 / 백제 12·13·14 / 신라 26·27·28)**: `01_front.png` + `02_left.png` + `03_right.png` + `04_back.png`
2. **프롬프트 복붙** — 폴더의 `prompt.txt`를 열고, 맨 위
   `=== 복사해서 붙여넣기 (메인) ===` ~ `=== 여기까지 ===` 사이의 **1줄 전체**를 복사해 메인 프롬프트 칸에 붙여넣는다.
   - 네거티브(제외) 프롬프트 칸이 있는 도구라면 `=== 복사해서 붙여넣기 (네거티브) ===` ~ `=== 여기까지 ===` 블록도 그대로 붙여넣는다.
   - 공용 필수 문구(구조·조명·품질 + 마갑은 말 몸체 차단)가 **이미 장비별 프롬프트 끝에 합쳐져 들어가 있다** — 따로 붙일 것 없음.
   - 장비별 말 몸통/투구/견갑/마갑 설명 + 공용 문구가 한 블록에 들어가 있고, 공용 문구는 **정확히 1회**만 들어간다.
3. **폴리곤·텍스처 설정** — 도구별 권장 설정은 §2. 폴리곤 권장: **원본 30K~50K(Quad 권장) → 블렌더 LOD0**
   - 모든 `prompt.txt` 맨 아래에도 `■ 입력 권장 파일:` / `■ 폴리곤 권장:` 한 줄이 들어가 있다.

---

## 2. 도구별 팁 (Tripo AI · Meshy)

| 도구 | 입력 | 권장 설정 |
|---|---|---|
| **Tripo AI** | Image to 3D → **Multi-view** · 2장(마갑 4장) | 최신 모델 · **Quad Remesh ON** · **Symmetry ON** · **Texture HD** |
| **Meshy** (주력) | Image to 3D → **Multi-image** · 2장(마갑 4장) | 최신 모델 · Topology **Triangle** · Polycount **8k~15k** · **PBR ON** · **Symmetry ON** |
| Rodin (Hyper3D) | Multi-Image · 2장(마갑 4장) | Quality High · Quad Mesh ON · Symmetry ON |
| Hunyuan3D | mv · 2장(마갑 4장) | steps 30~50 · guidance 5.0~5.5 · texture 1024 |

- **2장 vs 4장이 제일 중요하다**
  - 일반 63폴더: 좌·우 3/4뷰(`02_left34`·`03_right34`)는 90° 측면이 아니라 **약 20° 대각선 뷰**다 → 4장으로 넣으면 3/4뷰를 90° 옆면으로 오인해 형태가 비틀리거나 얇게 나온다. **2장(01_front + 04_back)으로 넣는다.**
  - 4장을 꼭 요구하는 도구라면: 01_front·04_back만 넣거나, 4장을 넣고 메인 프롬프트 **끝에 한 줄 덧붙인다** → `views 2 and 3 are 20-degree three-quarter diagonal views, not side views`
  - 마갑·마구 8폴더: `02_left`·`03_right`가 **실제 90° 좌·우 측면**이다 → **4장 그대로** 넣는다(보정 문구 불필요).
- **멀티뷰 순서**: 도구가 요구하는 순서(정면 → 옆 → 뒤)에 맞춰 넣는다. 어느 도구든 `01_front`가 정면이다. Meshy는 넣은 순서대로 매핑되므로 정면·뒤·좌·우 순서를 원하면 파일 순서만 바꿔 올려도 된다.
- **Symmetry**: 기본 ON. 비대칭 매듭·깃발 3갈래가 뭉개지면 OFF로 1회 재시도(특히 고구려 23 깃발).
- **공용 프롬프트 원본**: 최상위 `공용_프롬프트_20261229_pickle.txt` — 2장용/4장용 공용 필수 문구, 공용 네거티브 2종, 3/4뷰 20° 보정 한 줄, 폴리곤 한 줄을 따로 모아 둔 파일.

---

## 3. 말 몸체 제거 완료 내역 (2026-12-29)

- **전수 점검**: 마갑·마구 9폴더 × 4뷰 = 36장을 직접 열어 말 몸체(머리·목·다리·발굽·꼬리·몸통 피부·눈알) 유무 확인.
- **결과**: 8폴더는 원래부터 고스트(말 몸체 0). **고구려 23(개마마갑 슬림깃발, 7025)만 말 몸체가 있었다 → 4면 전부 말 제거·고스트 마갑+깃발로 교체 완료.**
- **교체 규격**: 1024×1024 PNG · 배경 `#E9E9E9` · 4컷 동일 스케일(공통 배율 1.3468, 최대 치수 800px · 여백 11.0%) · 중앙 정렬 · 워터마크·그림자·가이드선 0.
- **검수 그리드(로컬)**: `downloads/samguk-3d-split-20261229/_verify/barding_ghost_check_20261229.png` (9폴더×4뷰 + 고구려 23 교체 전/후 비교)
- **말 제거 전 원본 백업(로컬, 업로드 제외)**: `downloads/samguk-3d-split-20261229/_backup_horse_removed/고구려/23_마갑_개마마갑_슬림깃발_4면/`
- **고구려 23 프롬프트**: `shown on a dark brown horse / with horse body` 표현을 **ghost armor, no horse body** 기준으로 수정. 네거티브에 `horse body, horse head, horse legs, horse tail, hooves, rider, saddle bags` 포함.

| 국가 | 폴더 | 말 몸체 점검 | 조치 |
|---|---|---|---|
| 고구려 | `21_마구_경마구_안장_4면` | 말 몸체 0 (안장·굴레·고삐만) | 그대로 (2장 입력) |
| 고구려 | `22_마갑_개마반마갑_4면` | 말 몸체 0 (고스트) | 그대로 (4장) |
| 고구려 | `23_마갑_개마마갑_슬림깃발_4면` | ⚠ **말 몸체 있음** (머리·목·다리·발굽·꼬리) | ✅ **4면 말 제거·고스트 마갑 교체** (4장) |
| 백제 | `12_백제_황칠통마갑_4면_pickle` | 말 몸체 0 (고스트) | 그대로 (4장) |
| 백제 | `13_백제_황칠반마갑_4면_pickle` | 말 몸체 0 (고스트) | 그대로 (4장) |
| 백제 | `14_백제_안장만_심장형행엽_4면_pickle` | 말 몸체 0 (안장·행엽·굴레만) | 그대로 (4장) |
| 신라 | `26_신라5T_경마구_4면_pickle` | 말 몸체 0 (안장·경마구만) | 그대로 (4장) |
| 신라 | `27_신라6T_반마갑_4면_pickle` | 말 몸체 0 (고스트) | 그대로 (4장) |
| 신라 | `28_신라7T_전면마갑_4면_pickle` | 말 몸체 0 (고스트) | 그대로 (4장) |

---

## 4. `prompt.txt` 정비 내역 (71개 전부)

- 모든 `prompt.txt` 맨 위에 **복붙용 블록 2개**:
  - `=== 복사해서 붙여넣기 (메인) ===` : 장비 설명 + 공용 필수 문구 1회
  - `=== 복사해서 붙여넣기 (네거티브) ===` : 공용 네거티브 + 장비별 추가 네거티브
- 공용 필수 문구
  - 2장 입력(63폴더): `solid thickness, hollow armor shell only, empty interior, no human body, no mannequin, flat even lighting, unlit base color, no baked shadows, clean game-ready silhouette, crisp edges, isolated on plain light gray background.`
  - 4장 입력(8폴더, 마갑·마구): `solid thickness, hollow barding shell only, empty interior, no horse body, no horse head, no horse legs, no horse tail, no human body, no mannequin, flat even lighting, unlit base color, no baked shadows, clean game-ready silhouette, crisp edges, isolated on plain light gray background.`
- 공용 네거티브
  - 2장 입력: `human body, mannequin, skin, face, head, hands, baked shadows, harsh lighting, glossy blowout, text, watermark, floating debris, thin paper shell, open back holes` (+ 장비별 추가)
  - 4장 입력: 위 + `horse body, horse head, horse legs, horse tail, hooves, rider, saddle bags` (+ 장비별 추가)
- 맨 아래 한 줄 안내: `■ 입력 권장 파일:` (2장/4장) · `■ 폴리곤 권장: 원본 30K~50K(Quad 권장) → 블렌더 LOD0`
- 아래 참고 섹션(부위·적용·소스 시트·분할 뷰·출력 규격·권장 입력 안내·추천 옵션·비고)은 기존 그대로 유지(중복 메인/네거티브 본문은 생략 표시).

### 샘플 — `고구려/23_마갑_개마마갑_슬림깃발_4면/prompt.txt` 복붙 블록

```text
=== 복사해서 붙여넣기 (메인) ===
Goguryeo 7T full heavy horse barding (ghost armor, no horse body) with a slim black pennant: a steel chanfron with two round empty eye holes, a conical top boss and a riveted rim; a multi-tier lamellar crinet neck guard over the neck; a large lamellar chest plate and layered lamellar flank and crupper plates laced with dark red cord and edged in red leather; a brown leather saddle with a dark crimson diamond-quilted pad and stirrups; a tall slender black flag-pole rising from the saddle carrying a narrow black three-tailed pennant edged in dark red; empty hollow interior. solid thickness, hollow barding shell only, empty interior, no horse body, no horse head, no horse legs, no horse tail, no human body, no mannequin, flat even lighting, unlit base color, no baked shadows, clean game-ready silhouette, crisp edges, isolated on plain light gray background.
=== 여기까지 ===

=== 복사해서 붙여넣기 (네거티브) ===
human body, mannequin, skin, face, head, hands, horse body, horse head, horse legs, horse tail, hooves, rider, saddle bags, baked shadows, harsh lighting, glossy blowout, text, watermark, floating debris, thin paper shell, open back holes
=== 여기까지 ===

■ 입력 권장 파일: 01_front.png + 02_left.png + 03_right.png + 04_back.png (4장)
■ 폴리곤 권장: 원본 30K~50K(Quad 권장) → 블렌더 LOD0
```

---

## 5. 71폴더 체크리스트 (284 PNG + 71 prompt.txt)

- 고구려 23폴더 · 백제 18폴더 · 신라 30폴더 = **71폴더**
- PNG **284장**(71×4) + `prompt.txt` **71개** = **355파일**
- 최상위 3파일: `공용_프롬프트_20261229_pickle.txt` · `README_3D변환_분할입력_사용법_20261229_pickle.md` · `PROMPTS_삼국_71장_3D변환_가이드_20261229_pickle.md`
- **합계 358파일** (작업용 `_backup_horse_removed/` · `_verify/` · `_staging/`는 로컬 전용, 업로드 제외)

### 고구려 (23폴더)

| # | 폴더 | 입력 | PNG | prompt.txt |
|---|---|---|---|---|
| 01 | `01_1T_부민_삼베의복_4면` | 2장 | 4 | ✅ |
| 02 | `02_2T_3T_공용_흑색가죽갑옷_몸통_4면` | 2장 | 4 | ✅ |
| 03 | `03_2T_3T_4T_공용_가죽고깔두건_4면` | 2장 | 4 | ✅ |
| 04 | `04_3T_4T_5T_공용_민무늬_반구형투구_4면` | 2장 | 4 | ✅ |
| 05 | `05_4T_5T_6T맥궁_공용_짧은찰갑_몸통_4면` | 2장 | 4 | ✅ |
| 06 | `06_5T_6T맥궁_공용_찰갑견갑_버건디테두리_4면` | 2장 | 4 | ✅ |
| 07 | `07_5T_6T맥궁_공용_종장판투구_무장식_4면` | 2장 | 4 | ✅ |
| 08 | `08_6T_7T_무장_공용_긴찰갑_몸통_4면` | 2장 | 4 | ✅ |
| 09 | `09_6T_7T_무장_공용_흑철호항_견갑_4면` | 2장 | 4 | ✅ |
| 10 | `10_6T_무장_상급무장_공용_종장판투구_붉은말총_4면` | 2장 | 4 | ✅ |
| 11 | `11_7T_개마무사_붉은양귀날개_투구_4면` | 2장 | 4 | ✅ |
| 12 | `12_4T_경당수련병_도포_속가죽_몸통_4면` | 2장 | 4 | ✅ |
| 13 | `13_5T_7T_경당_조의선인_도포_속철갑_몸통_4면` | 2장 | 4 | ✅ |
| 14 | `14_6T_7T_경당_조의선인_흑철견갑_4면` | 2장 | 4 | ✅ |
| 15 | `15_7T_조의선인_호랑이_반면갑_4면` | 2장 | 4 | ✅ |
| 16 | `16_상급무장_군주_붉은비단_긴찰갑_몸통_4면` | 2장 | 4 | ✅ |
| 17 | `17_상급무장_붉은비단_호항_견갑_4면` | 2장 | 4 | ✅ |
| 18 | `18_군주_붉은비단_호항_견갑_진홍망토_4면` | 2장 | 4 | ✅ |
| 19 | `19_모사_갑주_몸통_4면` | 2장 | 4 | ✅ |
| 20 | `20_모사_절풍관모_4면` | 2장 | 4 | ✅ |
| 21 | `21_마구_경마구_안장_4면` | 2장 | 4 | ✅ |
| 22 | `22_마갑_개마반마갑_4면` | **4장** | 4 | ✅ |
| 23 | `23_마갑_개마마갑_슬림깃발_4면` | **4장** | 4 | ✅ |

### 백제 (18폴더)

| # | 폴더 | 입력 | PNG | prompt.txt |
|---|---|---|---|---|
| 01 | `01_백제군주_투구호항합체_4면_pickle` | 2장 | 4 | ✅ |
| 02 | `02_백제군주_견갑진홍망토_4면_pickle` | 2장 | 4 | ✅ |
| 03 | `03_백제군주_황칠판갑몸통_4면_pickle` | 2장 | 4 | ✅ |
| 04 | `04_백제대장군_숙위병_챙투구호항말총_4면_pickle` | 2장 | 4 | ✅ |
| 05 | `05_백제대장군_숙위병_견갑진홍반망토_4면_pickle` | 2장 | 4 | ✅ |
| 06 | `06_백제_황칠판갑견갑_단독_4면_pickle` | 2장 | 4 | ✅ |
| 07 | `07_백제대장군_금끈진홍반망토_업그레이드_4면_pickle` | 2장 | 4 | ✅ |
| 08 | `08_백제모사_갑옷몸통_업그레이드_4면_pickle` | 2장 | 4 | ✅ |
| 09 | `09_백제귀족_대장군무장_인동당초양각흉갑_4면_pickle` | 2장 | 4 | ✅ |
| 10 | `10_백제3T_공용둥근투구_4면_pickle` | 2장 | 4 | ✅ |
| 11 | `11_백제3T_공용황칠흉갑몸통_4면_pickle` | 2장 | 4 | ✅ |
| 12 | `12_백제_황칠통마갑_4면_pickle` | **4장** | 4 | ✅ |
| 13 | `13_백제_황칠반마갑_4면_pickle` | **4장** | 4 | ✅ |
| 14 | `14_백제_안장만_심장형행엽_4면_pickle` | **4장** | 4 | ✅ |
| 15 | `15_백제4T5T_공용챙투구_4면_pickle` | 2장 | 4 | ✅ |
| 16 | `16_백제6T_챙투구높은호항_4면_pickle` | 2장 | 4 | ✅ |
| 17 | `17_백제7T_높은투구높은호항_4면_pickle` | 2장 | 4 | ✅ |
| 18 | `18_백제5T_낮은목깃호항_4면_pickle` | 2장 | 4 | ✅ |

### 신라 (30폴더)

| # | 폴더 | 입력 | PNG | prompt.txt |
|---|---|---|---|---|
| 01 | `01_신라군주_투구_4면_pickle` | 2장 | 4 | ✅ |
| 02 | `02_신라군주_갑옷견갑일체_4면_pickle` | 2장 | 4 | ✅ |
| 03 | `03_신라군주_2갈래표대_4면_pickle` | 2장 | 4 | ✅ |
| 04 | `04_신라대장군_투구_4면_pickle` | 2장 | 4 | ✅ |
| 05 | `05_신라대장군_갑옷견갑호항일체_4면_pickle` | 2장 | 4 | ✅ |
| 06 | `06_신라대장군_남색망토_원톤_4면_pickle` | 2장 | 4 | ✅ |
| 07 | `07_신라모사_절풍관모_4면_pickle` | 2장 | 4 | ✅ |
| 08 | `08_신라모사_갑옷몸통_4면_pickle` | 2장 | 4 | ✅ |
| 09 | `09_신라국선_조우관_4면_pickle` | 2장 | 4 | ✅ |
| 10 | `10_신라국선_갑옷견갑일체_4면_pickle` | 2장 | 4 | ✅ |
| 11 | `11_신라국선_2갈래표대_원톤_4면_pickle` | 2장 | 4 | ✅ |
| 12 | `12_화랑3T4T_남색머리띠_4면_pickle` | 2장 | 4 | ✅ |
| 13 | `13_화랑3T_가죽흉갑몸통_4면_pickle` | 2장 | 4 | ✅ |
| 14 | `14_화랑5T_은철찰갑대퇴갑몸통_4면_pickle` | 2장 | 4 | ✅ |
| 15 | `15_화랑6T_갑옷견갑일체_4면_pickle` | 2장 | 4 | ✅ |
| 16 | `16_화랑4T5T6T_짧은2갈래표대_원톤_4면_pickle` | 2장 | 4 | ✅ |
| 17 | `17_시위부6T7T_공용투구_4면_pickle` | 2장 | 4 | ✅ |
| 18 | `18_시위부6T_민무늬갑옷호항일체_4면_pickle` | 2장 | 4 | ✅ |
| 19 | `19_시위부7T_쌍소용돌이갑옷호항일체_4면_pickle` | 2장 | 4 | ✅ |
| 20 | `20_보병3T_둥근철모_4면_pickle` | 2장 | 4 | ✅ |
| 21 | `21_보병3T_민판흉갑몸통_자락수정_4면_pickle` | 2장 | 4 | ✅ |
| 22 | `22_보병4T_서당몸통_4면_pickle` | 2장 | 4 | ✅ |
| 23 | `23_보병5T_금성몸통_4면_pickle` | 2장 | 4 | ✅ |
| 24 | `24_보병6T_월성창병몸통_4면_pickle` | 2장 | 4 | ✅ |
| 25 | `25_보병7T_장창당몸통_4면_pickle` | 2장 | 4 | ✅ |
| 26 | `26_신라5T_경마구_4면_pickle` | **4장** | 4 | ✅ |
| 27 | `27_신라6T_반마갑_4면_pickle` | **4장** | 4 | ✅ |
| 28 | `28_신라7T_전면마갑_4면_pickle` | **4장** | 4 | ✅ |
| 29 | `29_신라대장군_은사자수망토_원톤_4면_pickle` | 2장 | 4 | ✅ |
| 30 | `30_신라모사_갑옷몸통_업그레이드_4면_pickle` | 2장 | 4 | ✅ |

---

## 6. 생성 후 공통 후처리 (제작방침 표준 6단계)

Blender 리메시 → A-포즈(60°) 팔 벌림·어깨 정리 → 불필요 파츠(손·목·브로치 스터드 등) 제거 → `human_skeleton` Data Transfer(웨이트·버텍스 그룹) → FBX 3규칙 → 모딩 킷 `_d`·`_n` 먼저 + `use specular` 해제.
- 신발·장갑은 `YiGuThreeKingdoms` 기존 에셋 재활용. 100% 똑같은 단품은 다시 만들지 않는다.
- 장비별 주의사항(디테일 불일치·재활용 관계·스케일 기준)은 `PROMPTS_삼국_71장_3D변환_가이드_20261229_pickle.md` §2·§4·각 `prompt.txt` 비고 참고.
