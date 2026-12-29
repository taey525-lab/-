# 📦 삼국 확장 모드 · 무기 33종 3D 변환 단일 이미지 세트 (`2026-12-29 · pickle`)

> 2026-12-29 최종 확정된 **삼국 무기 33종**을 3D 변환기(Tripo AI · Meshy · Rodin · Hunyuan3D)에 **바로 넣는 단일 이미지 1장 + 복붙용 `prompt.txt`** 세트로 정비한 최종본.
> **사진 1장 넣고 → 프롬프트 복붙 → 끝.** (무기는 1장 = 1장비라 **4면 분할이 필요 없다**)

- **구성**: 33폴더 × (PNG 1장 + `prompt.txt` 1개) = **33 PNG + 33 prompt.txt = 66파일** + 이 README = **67파일**
- **경로**: `assets/진짜최종_20261227/3D변환_분할입력_20261229/무기_33종/`
- **장비별 폴더**: `무기_33종/{국가·분류}/<번호>_<이름>/{이름}_pickle.png` + `prompt.txt`
- **브랜치 / 부모 커밋**: `claude/project-thread-ry16v5` · 부모 `c8e3241cadf807b6bb2aa4b170b396fa596d8750` (2026-12-29 README 문구 정정 커밋 `c8e3241`)
- **원본 출처**: 2026-12-29 무기 리뉴얼 23종 + 특수 【신병】 3종 + 범용 【신병】 7종 확정본 가운데 **최신 고증 교체·확정본**(원반 코등이 제거 고증샤프, 삼족오 제거 민자 방패 `03b`, 범용신병 07 B안 단순 링 `07d`, 칠지도 B안 `02f_B`)을 그대로 사용
- **규격**: 전 PNG RGB · 배경 `#E9E9E9` 단색 · 누끼/투명도 없음 · 받침대·그림자·번호·워터마크 0 · 해상도는 파일별(§6 표)
- **기존 폴더 보존**: `무기_리뉴얼_20261229/`(23종·특수신병 3종·범용신병 7종·README)와 `3D변환_분할입력_20261229/`의 기존 갑옷 71폴더·상위 문서는 **수정·삭제하지 않았다.** 이 폴더는 그 옆에 새로 얹는 무기 전용 입력 세트다.

---

## 1. 초간단 3단계

1. **사진 1장 넣기** — 장비 폴더의 `{이름}_pickle.png` **1장만** 올린다(배경 `#E9E9E9` 단색 그대로, 누끼 필요 없음).
   - 검 세트는 칼과 칼집이 **한 장에 나란히** 있고, 활은 시위까지, 쇠뇌는 3/4 위쪽 시점에 노틀·활대·방아쇠·등자 고리가 다 들어 있다.
   - **분할 파일 없음** — 장비별 폴더에 PNG가 1장뿐이다.
2. **프롬프트 복붙** — 폴더의 `prompt.txt`를 열고, 맨 위
   `=== 복사해서 붙여넣기 (메인) ===` ~ `=== 여기까지 ===` 사이의 **1줄 전체**를 복사해 메인 프롬프트 칸에 붙여넣는다.
   - 네거티브(제외) 프롬프트 칸이 있는 도구라면 `=== 복사해서 붙여넣기 (네거티브) ===` ~ `=== 여기까지 ===` 블록도 그대로 붙여넣는다.
   - 공용 필수 문구(구조·조명·품질)와 무기별 재질·형태 포인트가 **이미 한 블록에 합쳐져 들어가 있다** — 따로 붙일 것 없음.
   - 프롬프트 칸이 없는 도구(예: Tripo Image to 3D)라면 이미지 1장만으로 생성한다. `prompt.txt`는 어떤 파츠를 남길지 판단할 때의 기준 문서로 쓴다.
3. **폴리곤·텍스처 설정** — 도구별 권장 설정은 §4. 폴리곤 권장: **원본 15K~30K(Quad 권장) → 블렌더 LOD0**
   - 모든 `prompt.txt` 맨 아래에도 `■ 입력 권장 파일:` / `■ 폴리곤 권장:` 한 줄이 들어가 있다.

---

## 2. 이 세트의 성격 — 무기는 분할 불필요

- 갑옷 71장(4면 턴어라운드)은 뷰별로 4장을 잘라 **2장(정면+뒷면)** 또는 **4장**을 넣는 분할입력 세트였다.
- **무기 33종은 1장 = 1장비**다. 4면 턴어라운드가 아니라 무기 한 자루/한 개를 정면(또는 3/4 시점)으로 그린 단일 그림이므로 **자를 필요 없이 PNG 1장을 그대로 넣는다.**
- 그래서 이 폴더에는 `01_front.png` 같은 분할 파일, 20° 보정 한 줄도 없다.
- **뒷면은 AI가 추정**한다. 검은 칼날 단면·칼집 두께, 방패는 뒷면 손잡이·팔걸이, 활은 활대 단면이 추정되므로 생성 뒤 Blender에서 두께·뒷면을 확인하고 보정한다(§5·§7).
- 이미지 1장에 두 파츠(칼+칼집, 화살통+화살)가 들어 있는 경우는 그대로 한 장에 넣는다 — 파츠 분리는 Blender에서 한다(장비별 `prompt.txt` 3D 변환 메모 참고).

---

## 3. `prompt.txt` 구조와 공용 프롬프트 (무기용)

모든 `prompt.txt`(33개 전부) 맨 위에 **복붙용 블록 2개**:

- `=== 복사해서 붙여넣기 (메인) ===` : 장비 설명(영문) + **공용 필수 문구 1회**
- `=== 복사해서 붙여넣기 (네거티브) ===` : **공용 네거티브** + 종류별·장비별 추가 네거티브

### 3-1. 공용 필수 문구 (종류별 · 메인 끝에 붙음)

| 종류 | 공용 필수 문구 |
|---|---|
| **검 + 칼집** (9종) | `solid thickness, single complete weapon set only, true straight blade and straight scabbard geometry as pictured, flat even lighting, unlit base color, no baked shadows, clean game-ready silhouette, crisp edges, isolated on plain light gray background.` |
| **검 단독** (신라 03 국선 대도 · 특수 02 칠지도) | `solid thickness, single complete sword only, true straight blade geometry as pictured, flat even lighting, unlit base color, no baked shadows, clean game-ready silhouette, crisp edges, isolated on plain light gray background.` |
| **방패 (보스 있음)** (백제 05·05b · 범용 07) | `solid thickness, solid flat-backed wooden plank shield with metal rim/boss, ready for handle/grip attachment in Blender, flat even lighting, unlit base color, no baked shadows, clean game-ready silhouette, crisp edges, isolated on plain light gray background.` |
| **방패 (보스 없음)** (고구려 03 · 신라 06) | `solid thickness, solid flat-backed wooden plank shield with metal rim, no boss, ready for handle/grip attachment in Blender, flat even lighting, unlit base color, no baked shadows, clean game-ready silhouette, crisp edges, isolated on plain light gray background.` |
| **창 · 대삭 · 대월부** (7종) | `solid thickness, single complete weapon only, straight solid shaft (extend length in Blender), flat even lighting, unlit base color, no baked shadows, clean game-ready silhouette, crisp edges, isolated on plain light gray background.` |
| **도끼** (고구려 05) | `solid thickness, single complete axe only, true straight shaft geometry as pictured, flat even lighting, unlit base color, no baked shadows, clean game-ready silhouette, crisp edges, isolated on plain light gray background.` |
| **활** (6종) | `solid thickness, single complete bow only, true reflexed bow limb shape as pictured, taut bowstring, flat even lighting, unlit base color, no baked shadows, clean game-ready silhouette, crisp edges, isolated on plain light gray background.` |
| **쇠뇌** (신라 05 · 특수 03) | `solid thickness, single complete crossbow only, 3D wooden stock + silver-iron trigger mechanism + bow limbs + foot stirrup, flat even lighting, unlit base color, no baked shadows, clean game-ready silhouette, crisp edges, isolated on plain light gray background.` |
| **화살통** (백제 07) | `solid thickness, single complete quiver only, open hollow wooden cylinder with separate simple arrows, flat even lighting, unlit base color, no baked shadows, clean game-ready silhouette, crisp edges, isolated on plain light gray background.` |

### 3-2. 공용 네거티브 (모든 메인 블록에 합쳐져 있음)

- 기본: `human body, mannequin, hands, skin, baked shadows, harsh lighting, glossy blowout, text, watermark, floating debris, duplicate object, stand, pedestal, floor shadow, multiple copies, cropped object`
- **칠지도(`특수신병/02`)만 예외**: 금상감 명문을 지우지 않도록 공용 `text`를 빼고 `watermark, caption, label, printed letters, random hanja`로 대체했다.
- 종류별 추가(합쳐짐):
  - 검: `Japanese disc tsuba, round disc guard, crossguard, curved katana blade, wakizashi, serrated edge, …`
  - 방패: `arm strap, hand grip, human arm, round shield, domed or curved shield, leather cover on front` (+ 민자·보스 유무에 맞는 `boss / emblem / lotus motif / openwork cutouts` 등)
  - 창·대삭·대월부: `bent shaft, curved shaft, broken shaft, detached head, multiple heads, sword` (+ 민자 창은 `pennant, flag, banner, tassel, cloth wrap`)
  - 도끼: `double-bit axe, double-bitted head, western fantasy axe, back spike, curved shaft, broken shaft, sword`
  - 활: `arrow, archer, quiver, slack string, broken limb, second bowstring, firearm, crossbow`
  - 쇠뇌: `bolt, arrow, scope, modern rifle, human hand, broken limb, second string, sling, wooden disc`
  - 화살통: `bow, human, hand, closed lid, fallen arrows, loose feathers`
- 장비별 추가 네거티브는 각 `prompt.txt`의 네거티브 블록에 들어 있다.

### 3-3. 고증 필수 문구 (33개 메인 블록에 반영)

- **모든 직도(한손·양손·범용·특수 칠지도 제외)**: `Korean Three Kingdoms straight single-edged blade with flush narrow collar sleeve (byeongyeon-geumgu), NO Japanese disc tsuba guard`
  - 원반 코등이(일본식 츠바) 제거 · 일체형 칼목(`병연금구`) · 곧은 외날 — 2026-12-29 고증 교체 원칙.
- **쇠뇌·천균노**: `3D wooden stock + silver-iron trigger mechanism + bow limbs + foot stirrup`
- **창·대삭·대월부**: `straight solid shaft (extend length in Blender)`
- **방패**: `solid flat-backed wooden plank shield with metal rim/boss, ready for handle/grip attachment in Blender`
  - 보스가 없는 **고구려 03 장육각형 방패(민자)·신라 06 방패**는 `metal rim, no boss`로 적었다(민자 방패에 보스를 넣지 않도록).
- **칠지도**: `seven-branched straight blade with subtle gold-inlaid inscription and bronze wing guard` (+ 명문 `泰和四年五月十六日丙午正陽造百煉鐵七支刀` 원문 그대로)

---

## 4. Tripo AI · Meshy 단일 이미지 추천 설정 (`HD Model` vs `Smart Mesh`)

> 2026-12-29 Tripo 공식 문서 FAQ·Credit Usage Reference 기준. **UI 명칭·크레딧은 버전에 따라 달라질 수 있으니 업로드 화면에서 확인한다.**

### 4-1. Tripo — `HD Model` vs `Smart Mesh`

| 항목 | **HD Model** (`H3.1` · `H3.5 Preview`) | **Smart Mesh** (`P1.0` · `P2.0`) |
|---|---|---|
| 성격 | 디테일 최대 · 고폴리 원본 — 렌더링·VFX·3D 프린팅·제품 비주얼, **나중에 리토폴로지할 게임 파이프라인**용 | 게임·애니메이션·실시간용 **구조화 메시(Quad)** · 폴리곤 낮음(500~25,000) |
| 크레딧(1회) | H3.1 **15** · H3.5 Preview **30** | P1.0 **35** · P2.0 **100** |
| 33종 합계(참고) | **495** (H3.1) / 990 (H3.5) | 1,155 (P1.0) / **3,300** (P2.0) |
| 이 세트 추천 | ✅ **기본 추천(H3.1)** — 어차피 블렌더에서 리메시·노멀 베이크하므로 값싸고 디테일이 잘 살아남는다 | 복잡한 1종(`특수 03 천균노` 또는 `신라 05 쇠뇌`)으로 **HD vs Smart Mesh 비교용** — P2.0은 무료 계정 체험 2회 |

- **입력은 이미지 1장**: Tripo `Image to 3D`에 `{이름}_pickle.png` 1장을 넣는다. 갑옷처럼 2장/4장 멀티뷰 칸(`Front·Left(90°)·Back·Right(90°)`)을 채울 필요가 없다.
- **더 각도를 보고 싶으면** Tripo 안의 `Generate Multi-Views`로 4면을 만든 뒤 Multi-view에 넣을 수 있다(HD Model·Smart Mesh 모두 지원). 단, 뒷면은 AI가 상상한 것이므로 정면 형상 검수는 원본 1장 기준으로 한다.
- **무료 플랜 주의**: 무료 플랜은 모델이 **공개**되고 내보내기(Export)가 **H2.5 15회 제한**이다. 33종을 본격적으로 뽑으려면 Pro 플랜(월 3,000 크레딧 · Export 무제한)이 깔끔하다.
- **폴리곤**: `prompt.txt`의 권장은 **원본 15K~30K(Quad 권장) → 블렌더 LOD0**. HD Model H3.1 원본은 고폴리이므로 Blender에서 리메시·감면한다.

### 4-2. 다른 도구 (같은 이미지 1장 입력)

| 도구 | 입력 | 권장 설정 |
|---|---|---|
| **Meshy** (주력) | Image to 3D → **Image** (1장) | 최신 모델 · Topology **Triangle** · Polycount **8k~15k** · **PBR ON** · **Symmetry ON** · HD/Ultra 품질 |
| **Rodin** (Hyper3D) | Image (1장) | Quality High · Quad Mesh ON · Symmetry ON |
| **Hunyuan3D** | Image (1장) | steps 30~50 · guidance 5.0~5.5 · texture 1024 |

- 검·창·도끼처럼 좌우 비대칭이 거의 없는 무기는 Symmetry ON이 잘 맞는다. 칠지도(가지 6개의 좌우 배열이 위아래로 어긋남)는 비대칭이므로 Symmetry **OFF** 권장.
- 얇은 칼날·창날·가지(칠지도)·화살은 Meshy에서 뭉개지기 쉬우므로 두께를 약간 보강하거나 Blender에서 판 두께로 보정한다.

---

## 5. 블렌더 실제 길이 스케일 가이드

> 이미지·3D 생성 단계에서는 **보기 좋게 두껍게** 뽑았다. 실제 스탯 길이는 **블렌더에서 자루(나무 부분)만 늘이는 방식**으로 맞춘다(실비율 그대로 AI에 넣으면 자루가 실처럼 얇아지고 창날이 뭉개짐).
> 아래 값은 위키·기존 README에 적힌 기준만 옮긴 것이고, 규정 수치가 없는 한손 검·양손 대도는 여기에 적지 않았다 — 블렌더에서 다른 장비와 비례만 맞춘다.

| 분류 | 해당 무기 | 블렌더 목표 길이 | 근거 |
|---|---|---|---|
| 보병 창 · 장창 | `백제 04` · `백제 04b` · `신라 04` · `범용 04` | **2~2.5m** | 무기 23종 README §7 |
| 기마창 · 대삭 | `신라 08` · `범용 03` | **3.5~5m** (대삭은 양 끝 고달·깃발) | 무기 23종 README §7 · 삼국-에셋-고증-레퍼런스 §2-3 |
| 양손 대월부 | `백제 03` | 150~170cm 시각 비율 · **자루를 살짝 더 길게 연장** | 무기 23종 README §3 · §7 |
| 한손 도끼 부월 | `고구려 05` | 65~75cm 비율 | 무기 23종 README §2 |
| 보병 장궁 | `백제 06` | 170~180cm 비율(사람 키) | 무기 23종 README §3 |
| 기마 단궁 · 맥궁 | `고구려 04` · `신라 07` · `특수 01` · `범용 05` · `범용 06` | 80~125cm · 게임 권장 **110~125cm** | 삼국-에셋-고증-레퍼런스 §1-1 |
| 목제 방패 | `고구려 03` · `백제 05` · `백제 05b` · `신라 06` · `범용 07` | 하위 약 75cm ~ **상위(5~7T) 약 100cm** · `고구려 03`은 약 100×45cm 비율 | 삼국-에셋-고증-레퍼런스 §2-4 · README §2 |
| 칠지도 | `특수 02` | 전체 **74.9cm** · 날 65~66.5cm · 가지 각 10cm · 폭 2.5cm · 두께 0.3cm | 삼국-에셋-고증-레퍼런스 §1-2 |
| 쇠뇌 (천보노 · 천균노) | `신라 05` · `특수 03` | T자형 목비(노틀) 50~68cm + 앞쪽 직각 탄성 활(~69cm) | 삼국-에셋-고증-레퍼런스 §1-3 |
| 한손 검 · 양손 대도 | `고구려 01·01c·02` · `백제 01·02` · `신라 01·02·03` · `범용 01·02` | 규정 수치 없음 — 다른 장비와 비례만 맞춘다. 양손 대도(`고구려 02`·`신라 03`)는 양손 체급 유지 | 무기 23종 README §7 |

- **자루만 늘리기**: `백제 03·04·04b`, `신라 04·08`, `범용 03·04`. 창날·목깃·깃발·꽁무니·그립은 그대로 두고 자루 구간만 길이 방향으로 늘린다.
- **방패 뒷면**: 이미지에 손잡이·팔걸이·끈이 없다 → Blender에서 부착한다. 앞면은 solid flat-backed 판으로 받는다.
- **검·칼집**: 환두 고리(삼족오·연꽃·삼파·용봉 등)는 별도 메시·해당 금속 재질로 떼고, 칼집은 별도 오브젝트로 분리한다. 일체형 칼목(`병연금구`)은 손잡이·칼날과 한 메시로 이어도 된다.

---

## 6. 33폴더 체크리스트 (33 PNG + 33 prompt.txt)

- 고구려 6 · 백제 9 · 신라 8 · 특수신병 3 · 범용신병 7 = **33폴더**
- PNG **33장** + `prompt.txt` **33개** + 루트 `README_무기_33종_3D변환_가이드_20261229_pickle.md` = **67파일**

### 고구려 (6종)

| # | 폴더 | PNG | prompt.txt | 해상도 | 바이트 | SHA-256 |
|---|---|---|---|---|---|---|
| 01 | `01_고구려_삼족오환두대도` | `01_고구려_삼족오환두대도_pickle.png` | ✅ | 864×1152 | 650,898 | `fa1ae10e2e74799dc40a92a0d256cf18b8747381297e96d6cde9be9ceaa7546c` |
| 01c | `01c_고구려_일반병종_무장식직도` | `01c_고구려_일반병종_무장식직도_pickle.png` | ✅ | 864×1152 | 741,409 | `77e211cc5285d03100503c587c82f215fa607fe567f1266f26aca7884b2901d4` |
| 02 | `02_고구려_조의대검` | `02_고구려_조의대검_pickle.png` | ✅ | 864×1152 | 701,893 | `d522dfa6bd8b872dc816d151c27e418a024c14ab3de904ac104bacef60199a85` |
| 03 | `03_고구려_장육각형방패_민자` | `03_고구려_장육각형방패_민자_pickle.png` | ✅ | 864×1152 | 833,316 | `8cc35f5bf8b90258d08160919494fbebfd01c26bacf4e7e048fd860dad70e511` |
| 04 | `04_고구려_백전맥궁_유목각궁` | `04_고구려_백전맥궁_유목각궁_pickle.png` | ✅ | 1024×1024 | 527,129 | `eb1e1070885b01a6a7ddbfc1b0b56dc5fdb123be71d63e66dd05221b6c8eab1f` |
| 05 | `05_고구려_부월_한손도끼` | `05_고구려_부월_한손도끼_pickle.png` | ✅ | 864×1152 | 716,163 | `1768d585e421741d8970aba1112bbbfb3fd95a4a63eb29a103326554ccfeeb84` |

### 백제 (9종)

| # | 폴더 | PNG | prompt.txt | 해상도 | 바이트 | SHA-256 |
|---|---|---|---|---|---|---|
| 01 | `01_백제_일반병종_무장식직도` | `01_백제_일반병종_무장식직도_pickle.png` | ✅ | 1024×1024 | 606,207 | `1b511c86e668ab5dc620bdce8745c9d5900353ff506c75d0c5676c9f77610c35` |
| 02 | `02_백제_귀족_환두대도` | `02_백제_귀족_환두대도_pickle.png` | ✅ | 864×1152 | 617,430 | `d7761abaa813319912bfa2ab48a7eb9c4ab2d909bc0792b295967c937bfbd1b8` |
| 03 | `03_백제_싸울아비_양손대월부` | `03_백제_싸울아비_양손대월부_pickle.png` | ✅ | 864×1152 | 778,830 | `6a396aca879f58d690d2f9745d7f6b432477651bab8278416d9e3f35ed06cd3b` |
| 04 | `04_백제_황칠철기_한손창` | `04_백제_황칠철기_한손창_pickle.png` | ✅ | 864×1152 | 691,976 | `28deab0caa15937a5b941c0c9539632e3c73abc9e066eb558094991247ad0436` |
| 04b | `04b_백제_일반병종_민자창` | `04b_백제_일반병종_민자창_pickle.png` | ✅ | 864×1152 | 587,912 | `bce9711f5e2f460940ef16ae6fc1053b0288cc35e52e00006d3e98f45b3ea141` |
| 05 | `05_백제_숙위병_방패` | `05_백제_숙위병_방패_pickle.png` | ✅ | 864×1152 | 1,054,220 | `02ed189bb97676811d1e25e167cc72351280d3af94b650b845001963b48b3a52` |
| 05b | `05b_백제_일반병종_민자방패` | `05b_백제_일반병종_민자방패_pickle.png` | ✅ | 864×1152 | 963,931 | `8136cecaad2d716048ed2434fc172aae61f7435dd1c099bd3f2583ae0ff678ae` |
| 06 | `06_백제_장궁` | `06_백제_장궁_pickle.png` | ✅ | 864×1152 | 678,988 | `059e7086406c0934ff14bf3d4fbf0c72d93be9136be0129e9393172993e3da1e` |
| 07 | `07_백제_장궁_화살통` | `07_백제_장궁_화살통_pickle.png` | ✅ | 1024×1024 | 756,774 | `041d98a57b69a0c69ea8d671db933f8190de42dfa1499377a0d49e68bd1f5393` |

### 신라 (8종)

| # | 폴더 | PNG | prompt.txt | 해상도 | 바이트 | SHA-256 |
|---|---|---|---|---|---|---|
| 01 | `01_신라_일반병종_무장식직도` | `01_신라_일반병종_무장식직도_pickle.png` | ✅ | 864×1152 | 614,125 | `745aaed3157ef9a498dc94fa4b0e9aa5c86b83ca2f9317d5d618d6d28d2e9c81` |
| 02 | `02_신라_귀족_환두대도` | `02_신라_귀족_환두대도_pickle.png` | ✅ | 1024×1024 | 578,571 | `2099e1325c4962b4eba7119533cd1528ff8c5a7d5a818e0088fb1590fa854781` |
| 03 | `03_신라_국선_외날양손대도` | `03_신라_국선_외날양손대도_pickle.png` | ✅ | 864×1152 | 711,432 | `a238030c257e118f895b0c1b5c8672592be9879fe79ec7140bc45e76c38a20fe` |
| 04 | `04_신라_장창당_장창` | `04_신라_장창당_장창_pickle.png` | ✅ | 756×1344 | 705,224 | `e08fdcb7b720b2c0633cd6c5e81d0a0f893ba8d7d8b1be5be9e69f2533b07e2b` |
| 05 | `05_신라_천보노당_쇠뇌` | `05_신라_천보노당_쇠뇌_pickle.png` | ✅ | 1152×864 | 899,505 | `bdc55eb8db1aa1439c19cc832080154040801f831910601d05611ddb733fa7e2` |
| 06 | `06_신라_방패_일자상단` | `06_신라_방패_일자상단_pickle.png` | ✅ | 1024×1024 | 851,872 | `2cf5f20b84fb52c0e3d85acbc42c68c143d209cdfaeef30eecd18eb8f31a25af` |
| 07 | `07_신라_국선_기마활` | `07_신라_국선_기마활_pickle.png` | ✅ | 864×1152 | 698,065 | `e854766631b2954c4e12b6d3e1d1609e012205d64e8583963302a42130f4a05a` |
| 08 | `08_신라_국선_기마창` | `08_신라_국선_기마창_pickle.png` | ✅ | 864×1152 | 657,142 | `d9cc277495f0b4e179445b8d596366c07faadfa6e40ae2c0884fc1bac60ab655` |

### 특수 【신병】 (3종)

| # | 폴더 | PNG | prompt.txt | 해상도 | 바이트 | SHA-256 |
|---|---|---|---|---|---|---|
| 01 | `01_신병_고구려_주몽맥궁` | `01_신병_고구려_주몽맥궁_pickle.png` | ✅ | 864×1152 | 710,548 | `44cfa312c0420122875ebc35ee633d98718138fd65906069dc7245c2a2f3a04b` |
| 02 | `02_신병_백제_칠지도` | `02_신병_백제_칠지도_pickle.png` | ✅ | 864×1152 | 797,073 | `ed77cb57d8d019b1c1fd3c79a0c79b881d0f18b86b5b8b693e6532d54e76a99f` |
| 03 | `03_신병_신라_천균노` | `03_신병_신라_천균노_pickle.png` | ✅ | 1152×864 | 993,863 | `8a7173c30e142886888b232a59dba1c36a99b0165ab75e254102f8ff7e27176c` |

### 범용 【신병】 (7종)

| # | 폴더 | PNG | prompt.txt | 해상도 | 바이트 | SHA-256 |
|---|---|---|---|---|---|---|
| 01 | `01_범용신병_금동용봉환두대도` | `01_범용신병_금동용봉환두대도_pickle.png` | ✅ | 864×1152 | 829,767 | `a4e2919f04a1357ec319be5db8b0fad0b81f3d072b39484e3d9765ae8d4bd424` |
| 02 | `02_범용신병_은환두대도` | `02_범용신병_은환두대도_pickle.png` | ✅ | 1344×756 | 736,540 | `90626b4be8479c7a35daac380a0a32d5a4ad7eb2c91866db15b6215ecee21444` |
| 03 | `03_범용신병_고구려대삭` | `03_범용신병_고구려대삭_pickle.png` | ✅ | 864×1152 | 646,781 | `8233b9e47e7e65fd78b8da752da1747cc2b80c286ff42137e0c41952b0344bd0` |
| 04 | `04_범용신병_삼한장창` | `04_범용신병_삼한장창_pickle.png` | ✅ | 756×1344 | 626,502 | `d329d42252b3dedc5a3b7b5071eec2ec5d491a1fdeeb9c31e08ace1a2f8c64b3` |
| 05 | `05_범용신병_각맥궁` | `05_범용신병_각맥궁_pickle.png` | ✅ | 864×1152 | 730,827 | `9ec4589eb6f39314330754b3053f7e1b2464d6cc0d82f23c18398fd38ccd1d1c` |
| 06 | `06_범용신병_월성궁` | `06_범용신병_월성궁_pickle.png` | ✅ | 864×1152 | 687,825 | `044da35c7d50fed2baa00277ea54b90b03048323761e795c49516dc7ba7bcaaa` |
| 07 | `07_범용신병_백제방패_단순링` | `07_범용신병_백제방패_단순링_pickle.png` | ✅ | 864×1152 | 1,124,812 | `b31dd4b13f5582a86f534cfda9595d170cc279fa90650781e01aeec58d2d1b59` |

---

## 7. 이 폴더에 없는 것 · 제외 목록 (오해 방지)

- **`09_신라_천보노당_볼트통`** — 사용자가 배너로드 **바닐라(기본) 볼트통 메시의 텍스처만 남색 + 은철로 바꿔 쓰기로 확정**해 제외했다. 이미지는 로컬 `downloads/weapons-reboot-20261229/silla/`에만 있다. 그래서 `신라/`는 8종(01~08)뿐이다.
- **`부여 고검`** — 고구려 장수 `고계수`의 일반 고유 무기(한손검)로, 특수 【신병】 3종·범용 【신병】 라인업과 무관해 사용자 "부여고검 빼주세요"로 제외. 생성하지 않았다.
- **구버전·탈락본** — 다음은 로컬에만 있고 이 폴더에 올리지 않았다.
  - 칼: 원반 코등이 버전(교체 전 8장) · `고구려 01b` 민환두대도 · `고구려 02` 리뉴얼/리뉴얼_v2/외날양손_v3 · `백제 01` 원본 · `신라 01`/`02` 원본 · `신라 03` 원본
  - 방패: `고구려 03` 삼족오 원본 · `03c` 철보스(B안 후보) · 구 `07` 원본(투각·연꽃 메달리온) · `07b` 샤프 · `07c` 민자(A안) · `08` 삼한방패 파형동기
  - 칠지도: `02`, `02b`, `02c`, `02d`, `02e`, `02f_A`
  - 범용신병: `01`, `01b`, `01c` 금동 용봉 초안 · `02` 초안 · `03` 초안 · `04` 초안
  - 샘플: `sample_01~03`(3국 실전형 샘플 3장)
- **`무기_리뉴얼_20261229/` 폴더의 기존 파일은 수정하지 않았다.** 이 세트의 PNG는 그 폴더의 최신 확정본과 같은 이미지 내용(덮어쓰기 교체본 포함)을 이 세트의 폴더 구조·파일명으로 다시 묶은 것이다. 단 **삼한 방패**는 별도 PNG 없이 `고구려/03_고구려_장육각형방패_민자`를 재활용한다.
- 갑옷 71장 분할입력 세트(`../` 루트의 `고구려/`·`백제/`·`신라/`·`공용_프롬프트_20261229_pickle.txt`·README 2종)는 손대지 않았다.

---

## 8. 생성 후 공통 후처리 (Blender)

1. **리메시 · 감면** — HD Model 원본(고폴리)을 Quad 리메시·LOD0로 정리.
2. **파츠 분리** — 검: 칼날+손잡이 / 환두 고리 / 칼집. 창·대삭·대월부: 창날·목깃 / 깃발 / 자루 / 꽁무니. 활: 활대 / 고자 / 그립 / 시위. 쇠뇌: 노틀 / 방아쇠 함 / 활대 / 시위 / 등자 고리. 화살통: 통 / 화살 / 멜빵.
3. **스케일** — §5 길이 기준. 자루만 늘리고 머리 파츠는 그대로.
4. **두께 보정** — 얇은 칼날·창날·칠지도 가지·화살대는 판 두께로 보강.
5. **방패 뒷면** — 손잡이·팔걸이·끈 부착, 평평한 뒷면 유지.
6. **FBX 내보내기** — 모딩 킷 규칙(`_d`·`_n` 먼저, `use specular` 해제)은 기존 제작방침과 동일.

---

## 9. 관련 문서

- 상위 3D 변환 분할입력(갑옷 71장) 사용법: [`../README_3D변환_분할입력_사용법_20261229_pickle.md`](../README_3D변환_분할입력_사용법_20261229_pickle.md)
- 상위 갑옷 프롬프트 가이드: [`../PROMPTS_삼국_71장_3D변환_가이드_20261229_pickle.md`](../PROMPTS_삼국_71장_3D변환_가이드_20261229_pickle.md)
- 무기 리뉴얼 23종 README: [`../../무기_리뉴얼_20261229/README_무기리뉴얼_23종_20261229_pickle.md`](../../무기_리뉴얼_20261229/README_무기리뉴얼_23종_20261229_pickle.md)
- 특수 【신병】 3종 README: [`../../무기_리뉴얼_20261229/특수신병_3종/README_특수신병_3종_20261229_pickle.md`](../../무기_리뉴얼_20261229/특수신병_3종/README_특수신병_3종_20261229_pickle.md)
- 범용 【신병】 7종·고증 교체 README: [`../../무기_리뉴얼_20261229/범용신병_7종/README_범용신병_7종_및_고증교체_20261229_pickle.md`](../../무기_리뉴얼_20261229/범용신병_7종/README_범용신병_7종_및_고증교체_20261229_pickle.md)
- 고증 레퍼런스(로컬 위키): `samguk-wiki/삼국-에셋-고증-레퍼런스.md` §1(특수 【신병】)·§2(범용 【신병】·무기 길이)
