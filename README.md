# 🇦🇪 두바이 출장 가이드 (건우 · 12.5–12.12)

남자친구 **고건우** 님의 두바이 출장(2026-12-05 ~ 2026-12-12)을 위한 공유 웹 가이드.
영진 님이 숙소·출장지·스팟을 등록하면 건우 님 기기에서도 같은 화면으로 보인다.

- **사이트**: https://djdufs.github.io/Dubai-/
- 정적 `index.html` 한 장 + PWA(`manifest.json`, `sw.js`, 아이콘)

## 디자인 — Arabian Charcoal & Champagne Gold (단일 테마)
- 차콜 다크 바탕(`--bg #141416`)·카드(`#1E1E22`)·보조면(`#26262C`), 기본 보더 `#35332E`, 골드 헤어라인 `#5C4A2E`, 샴페인 골드 포인트 `#E3BA76`. 글씨는 `#F6F4EF / #D6D1C7 / #9C968B`.
- **서체는 Pretendard · Noto Sans KR 계열 산세리프 하나로 통일**(Cormorant Garamond 세리프·모노스페이스 제거). 숫자는 `tabular-nums`만 사용.
- **헤더**: 최상단에 아라베스크 다이아몬드 문양 띠(`#2B261E`, SVG repeat-x) + 아래 샴페인 골드 헤어라인. 브랜드는 `DXB · ARABIAN BRIEF`, 아이브로 `ARABIAN DESK · DXB`.
- **홈 항공편 카드**: 보딩패스 반원 노치·바코드 스텁·버건디 띠를 걷어내고 이중 골드 헤어라인 테두리(안쪽 1px `#2B261E` 인셋) + `KE5951 · D-n` 알약 배지 + `ICN — 10h 25m — DXB` 모던 고딕 레이아웃.
- **쇼핑 카드**: 수하물 태그 세로 점선 제거, 라운드 카드(`border:1px solid #5C4A2E`, 구매 완료 시 `#35332E`로 가라앉음). 주체 배지는 다크 대비용 소프트 틴트 배경 + 밝은 글씨(영진 부탁 `#F0CA86 / #2B2316 / #6B542E`).
- 완료 상태 그린은 `#4ADE80` 글씨 · `#12291C` 배경 · `#1E5E3A` 보더. 지도(Leaflet)는 `#1E1E22` 배경·`#F6F4EF` 글씨·`#5C4A2E` 보더로 다크에 맞춤.
- **테마는 아라비안 하나로 고정** — 이전 `boarding`/`centurion` 값이 `localStorage`에 남아 있어도 첫 진입부터 아라비안으로 뜬다(헤더 테마 전환 버튼 제거).
- 스태킹: Leaflet 내부 z-index(400~1000)가 모달 위로 새지 않도록 `#map`·`.leaflet-container`·`.mapcard`에 `position:relative; isolation:isolate`를 주고, `.sheet` 2000 · `.toast` 2100 · `.lb` 2200으로 올렸다.

## 항공
| 구분 | 편명 | 출발 | 도착 | 기재 |
|---|---|---|---|---|
| 출국 | KE5951 (에미레이트 운항) | 12.5(토) 23:40 인천 T1 | 12.6(일) 05:05 두바이 T3 | A380-800, 10h 25m |
| 귀국 | KE5952 | 12.12(토) 03:30 두바이 T3 | 12.12(토) 16:55 인천 T1 | A380-800, 8h 25m |

## 기능
1. **듀얼 시계** — 서울(KST) / 두바이(GST, -5h) 실시간, 출국·체류·귀국 D-Day 카운트다운, 항공편 카드
2. **장소 등록/수정/삭제** — 숙소 / 출장지 / 맛집·카페 / 관광·쇼핑. OpenStreetMap(Nominatim) 주소 검색으로 위·경도 자동 채움, 좌표 직접 입력, 체크인·방문 시간, 예약번호·메모. Supabase에 저장되어 두 기기에서 20초 폴링으로 동기화
3. **장소 탭 안에 통합된 지도(Leaflet + Esri dark)** — 장소 탭 상단에 지도 카드(236px) + 범례, 구분별 색상 핀, 핀/카드에서 Google Maps 길찾기. 하단 탭은 `홈 · 장소 · 쇼핑 · 연락 · 더보기` 5개이고, 장소 탭 진입 시 `invalidateSize()`로 타일이 잘리지 않게 한다.
4. **두바이 날씨** — Open-Meteo 현재·7일 예보 + 12월 복장 가이드
5. **환율 계산기** — AED↔KRW, 실시간 환율(open.er-api.com) 실패 시 기본값/직접 수정
6. **택시·주문 카드** — 등록한 숙소·출장지 주소를 큰 글씨 화면으로 (아랍어·영어 문구 포함), 아랍어 생존 문구 복사
7. **아랍맨 AI 상담** — 우측 하단 아바타 FAB("도와줘요 아랍맨") → 바텀시트 대화. Gemini Edge Function `dubai-ai`가 사이트의 실시간 데이터(항공편·등록 장소·날씨·환율·준비물·톡)를 컨텍스트로 받아 한국어 반말로 답한다. 빠른 질문 칩 4종.
8. **연락 톡·사진첩**(`커플`→`연락`으로 명칭 변경, 테이블 `dubai_notes` 유지) — 접속자 선택(건우/영진, sessionStorage), 메모·사진(1400px JPEG 0.82 압축 후 Storage 업로드)
9. **출장 준비물 체크리스트 — 캐리어(위탁) / 백팩(기내) 두 그룹** — 카드 상단에 전체 진행률, 아래로 `🧳 캐리어 · 위탁수화물`과 `🎒 백팩 · 기내수화물` 두 섹션이 각자 `완료/전체` 카운트를 갖고 나뉘어 보인다. 그룹마다 체크·추가·삭제가 되고 추가 입력창도 그룹별로 하나씩 있다(예: 캐리어에 `우비`, 백팩에 `넥밴드`). Supabase `dubai_checklist`에 저장돼 두 기기에서 20초 폴링으로 공유된다.
    - **그룹 저장 방식**: `dubai_checklist`에는 카테고리 컬럼이 없고 DDL 권한이 없어서, 라벨 앞에 `[캐리어] ` · `[백팩] ` 접두어로 그룹을 붙여 저장한다(화면에는 접두어를 떼고 보여줌). 접두어가 없는 예전 항목은 `미분류` 섹션에 모이고, 나중에 그룹 컬럼을 추가하면 그 컬럼을 우선 쓰도록 바꾸면 된다.
10. **아랍어 생존 문구 10종 — 발음 듣기** (생존 탭) — 고정 문구마다 아랍어 원문·로마자 발음·복사·스피커 버튼. 음성은 레포에 박제된 MP3(`assets/audio/phrase-01.mp3`~`phrase-10.mp3`, `ar-AE-HamdanNeural`)를 재생하고, MP3 로드가 실패하면 서버 TTS로 이어서 재생한다(마지막에만 `speechSynthesis`).
11. **실시간 번역기** (생존 탭 하단) — 한국어/영어 입력 → 아랍어 원문(로마자 발음)·영어 표현·현지 한 줄 팁. `dubai-ai` 함수에 `mode:'translate'`로 보내고 프론트 `parseTrJSON()`이 파싱한다. 결과는 `듣기` · `복사` · `다시`, 같은 문장은 `localStorage`에 캐시.
    - `듣기`는 **서버 TTS**(`mode:'tts'`)로 받은 아랍어 오디오를 재생한다 — 기기에 아랍어 음성팩이 없어도 소리가 난다. 버튼은 `준비 중…` → `멈추기`로 바뀌고, 받은 오디오는 문장별 메모리 캐시(최대 12개 blob URL)라 다시 누르면 즉시 재생된다. 실패했을 때만 "다시 눌러 주세요" 토스트가 뜬다.
12. **두바이 쇼핑 · 선물 체크 보드** (쇼핑 탭) — 품목명·카테고리·예상 가격(AED 입력 시 KRW 자동 환산)·수량·메모·부탁 주체·사진으로 위시리스트를 관리한다. Supabase `dubai_shopping`에 저장돼 두 기기에서 20초 폴링으로 공유된다.
    - **부탁 주체 강조**: 카드 최상단에 `영진 부탁`(골드)·`건우 픽`(블루)·`춘천형님`(세이지)·`지인·회사`(웜) 같은 주체 배지를 띄우고, 그 아래 `부탁 주체` 필터 칩(등록된 requester 자동 추출 + 프리셋)과 `주체별로 묶어보기` 토글(주체명 · 품목 수 · 예상 합계 AED)을 둔다. 주체별 색은 라이트/다크 팔레트를 따로 쓴다.
    - **구매 상태 토글**: 카드 우측 상단 알약 버튼이 `구매예정` ↔ `✓ 구매완료`로 즉시 바뀌고, Supabase `done`과 상단 요약(전체/구매 완료/예상 총액)에 바로 반영된다(기존 왼쪽 체크박스와 같은 `toggleShop`).
    - **✨ AI 구매팁**: 카드의 `✨ AI 구매팁` 버튼 또는 입력 시트 메모 옆 `✨ AI 추천`을 누르면 `dubai-ai`(chat 모드)가 "어디서 사면 좋은지 + 한 줄 팁"을 받아 `memo`에 저장한다. 메모를 비워 두고 저장하면 등록 직후 자동으로 채워 넣는다(1회 재시도, 실패 시 토스트).
13. **아랍맨의 선물 추천 팁 — 접었다 펼치는 카드** (쇼핑 탭 상단) — 기본은 아바타 + `펼쳐보기 ▾` 한 줄로 접혀 있고, 펼치면 `mode:'gift_tip'` 호출과 60초 자동 갱신이 시작된다(`접기 ▴`로 다시 멈춤). — `dubai-ai` 함수의 `mode:'gift_tip'`을 호출해 품목명·예상 가격·구매처·아랍맨 반말 한 줄을 받아 카드로 띄운다. 이미 보여준 품목(최근 14개)과 위시리스트 품목을 프롬프트에 넣어 중복을 피하고, 60초 카운트다운 후 자동 교체된다(탭을 벗어나거나 화면이 꺼지면 멈추고, 중복 호출은 가드). `↻ 다른 추천`으로 즉시 새로 받을 수 있고 `＋ 위시리스트에 담기`를 누르면 그 품목이 보드에 바로 추가된다. 호출이 실패하면 큐레이션된 오프라인 추천 12종으로 대체해 카드가 비지 않는다.

## Supabase
- Project ref와 키는 `index.html` 상단 `SUPA`, `SUPA_KEY` 상수에 있다. **Publishable 키만** 프론트에 쓰고 Secret Key는 절대 넣지 않는다.
- 스키마·RLS·Storage 정책: [`supabase/schema.sql`](supabase/schema.sql)
  - 테이블 `dubai_places`, `dubai_notes`, `dubai_checklist`, `dubai_shopping` (RLS: anon/authenticated 전체 허용 — 두 사람만 아는 링크 공유 전제)
  - Storage 버킷 `dubai-photos` (public, 읽기/쓰기/삭제 정책 포함)
- 테이블이 없거나 연결이 안 되면 사이트는 자동으로 **이 기기 저장(localStorage)** 모드로 떨어지고 상단에 안내 배너가 뜬다.

## Edge Function `dubai-ai`
- `supabase/functions/dubai-ai/index.ts` (Deno, `verify_jwt: false`, CORS `*`)
- `GEMINI_API_KEY`는 Supabase 프로젝트 Secrets에만 등록한다(코드·저장소 금지).
- `mode` 네 갈래: 없음/`chat`(아랍맨 상담, 입력 `{messages, context}`), `translate`(번역기, JSON 한 개), `tts`(아랍어 오디오, 입력 `{text, lang?, voice?}`), `gift_tip`(선물 추천 한 건, 입력 `{seen, wishlist}` → `{ok, tip:{item, price_aed, where, category, tip}}`).
- `mode:'gift_tip'`은 전용 시스템 프롬프트(temperature 1.05)로 JSON 하나만 받고, 코드펜스·잡설은 `parseLooseJson()`이 잘라낸다. 응답은 실측 0.8~1.4초.
- 모델: `gemini-3.1-flash-lite` 1순위 → `gemini-3.6-flash` → `gemini-3.5-flash` → `gemini-2.5-flash-lite` → `gemini-2.5-flash`. 1순위가 3.5초 안에 답하지 않으면 다음 모델을 **함께 출발**시키고(먼저 성공한 응답 채택), 한 번 시도는 12초에서 끊는다 — 특정 모델이 503(과부하)일 때 전체가 붙잡히지 않게.
- `mode:'translate'`는 전용 시스템 프롬프트(걸프 방언 톤, temperature 0.2)로 JSON만 돌려준다.
- `mode:'tts'` 응답: `{ok, engine, mime, bytes, ms, audio(base64)}` (+ 캐시 hit이면 `cached:true`). 실측 2~3초, 3초 분량 WAV ≈ 180KB(base64 240KB). 같은 텍스트는 함수 인스턴스 메모리에 캐시(≤6MB).
- 번역기는 같은 함수를 그대로 쓴다. 서버는 `mode` 필드를 무시하므로, 요청 본문에 `mode:'translate'`와 JSON만 출력하라는 지시 프롬프트를 넣고 프론트 `parseTrJSON()`이 `{arabic, pronunciation, english, tip}`을 파싱한다(코드펜스·앞뒤 잡설은 잘라냄). 응답은 보통 1~2초, 모델 폴백 시 수 초 걸릴 수 있어 25초 타임아웃 + `다시 시도` 버튼을 둔다.

## 오디오(`assets/audio/`)
- 10개 생존 문구의 아랍어 발음 MP3. 생성: `pip install edge-tts` → `edge-tts`의 `ar-AE-HamdanNeural`(rate `-8%`), 24kHz 모노.
- `sw.js` 셸 캐시(`dubai-shell-v5`)에 포함되어 오프라인에서도 재생된다. 문구를 바꿀 때는 `index.html`의 `PHRASES`와 MP3를 같이 갱신한다.
- `silent.wav` — iOS가 제스처 밖 `play()`를 막는 문제를 피하려고 첫 터치에서 이 무음 파일로 오디오 요소를 미리 열어 두는 용도(50ms).
- 번역기·MP3 실패 폴백 음성은 서버에서 만든다: **Gemini TTS `gemini-3.8-flash-tts`**(voice `Sadaltager`, `audio/wav` 반환) 1순위 → `gemini-3.8-flash-lite-tts` / `gemini-3.1-flash-tts-preview` / `gemini-2.5-flash-preview-tts`(PCM 24kHz에 WAV 헤더 부착) → 최종 폴백 구글 번역 음성(`translate_tts`, MP3). TTS 모델·보이스는 `GEMINI_TTS_MODEL`·`GEMINI_TTS_VOICE` Secret으로 바꿀 수 있다.

## 스크린샷
| 파일 | 내용 |
|---|---|
| `screenshots/01-홈-대시보드-듀얼시계-항공편.png` | 듀얼 시계·D-10·항공편 카드 (이전 테마) |
| `screenshots/02-장소-등록-목록.png` | 장소 목록·추천 스팟 |
| `screenshots/03-지도-핀-길찾기.png` | 지도 핀(공항·숙소) |
| `screenshots/04-아랍맨-AI상담.png` | 아랍맨 대화(실제 응답) |
| `screenshots/05-택시카드-큰글씨.png` | 택시 카드 큰 글씨 |
| `screenshots/06-커플톡-사진.png` | 커플 톡·사진 |
| `screenshots/07-아랍어-생존문구-발음듣기-MP3.png` | 생존 문구 10개 + 🔊 재생 중(첫 행 하이라이트) |
| `screenshots/08-실시간-번역기-결과.png` | 실시간 번역기 — 실제 번역 결과(아랍어·로마자·영어·팁) |
| `screenshots/09-실시간-번역기-서버TTS-듣기-재생중.png` | `🔊 듣기` → 서버 TTS 재생 중(`⏸ 멈추기`) |
| `screenshots/10-쇼핑보드-아랍맨-선물팁.png` | 쇼핑 탭 — 아랍맨 선물 추천 카드(60초 카운트다운)·요약·필터 |
| `screenshots/11-쇼핑-품목추가-시트.png` | 품목 추가 시트(카테고리·AED→KRW·수량·요청자·사진) |
| `screenshots/12-쇼핑보드-위시리스트-담기.png` | 위시리스트에 담기 → 보드·요약(개수·완료·총액 AED/KRW) 반영 |
| `screenshots/13-쇼핑보드-수정-요약금액.png` | 품목 수정(70 AED ×2)·요청자 태그·사진·합계 320 AED |
| `screenshots/14-centurion-home.png` | **센츄리온 테마** 홈 — DXB 칩·PRIVATE MEMBER DESK·D-8·항공권 다이어리 |
| `screenshots/15-centurion-spots.png` | 센츄리온 테마 장소 — SVG 칩·추천 스팟 |
| `screenshots/16-centurion-map.png` | 센츄리온 테마 지도 — 다크 타일·핀 |
| `screenshots/17-centurion-arabic.png` | 센츄리온 테마 아랍어 생존 문구 — 스피커 아이콘·복사 |
| `screenshots/18-centurion-shopping.png` | 센츄리온 테마 쇼핑 — 아랍맨 선물 추천·요약·칩 |
| `screenshots/19-centurion-couple.png` | 센츄리온 테마 커플 톡 — 로즈골드 전송 버튼 |
| `screenshots/20-boardingpass-home.png` | **보딩패스 테마** 홈 — KE5951 띠·ICN↔DXB·절취선·바코드 스텁·D-4 |
| `screenshots/21-boardingpass-shopping-collapsed.png` | 쇼핑 탭 — 아랍맨 추천 `펼쳐보기` 접힌 상태 |
| `screenshots/22-boardingpass-shopping-cards.png` | 쇼핑 카드 — 주체 배지·구매예정/완료 토글·수하물 태그 점선·✨ AI 구매팁 |
| `screenshots/23-boardingpass-grouped.png` | 주체별로 묶어보기 — 주체명·품목 수·합계 AED |
| `screenshots/24-boardingpass-gift-open.png` | 아랍맨 선물 추천 펼친 상태(60초 타이머·담기/다른 추천) |
| `screenshots/25-boardingpass-sheet.png` | 품목 추가 시트 — `부탁한 사람 · 드릴 사람` 라벨·퀵버튼 5종·✨ AI 추천 |
| `screenshots/26-boardingpass-sheet-ai.png` | 입력 시트에서 ✨ AI 추천으로 메모 자동 채움 |
| `screenshots/27-boardingpass-places-map.png` | 장소 탭에 통합된 지도(핀·범례·필터·목록) |
| `screenshots/28-boardingpass-contact.png` | 연락 탭(구 커플) — `연락 · 메모` 톡 |
| `screenshots/29-centurion-home-bpv7.png` | 센츄리온 테마 홈 — 같은 탑승권 히어로(다크 버전) |
| `screenshots/30-arabian-home.png` | **아라비안 차콜 테마** 홈 — 아라베스크 띠·이중 골드 테두리·`KE5951 · D-4`·ICN—10h25m—DXB |
| `screenshots/31-arabian-places-map.png` | 장소 탭 — 다크 지도·골드 헤어라인 범례 |
| `screenshots/32-arabian-place-sheet-over-map.png` | `+ 장소 추가` 시트가 지도 **위로** 올라온 상태(z-index 수정 검증) |
| `screenshots/33-arabian-shop-gift.png` | 쇼핑 탭 — 아랍맨 선물 추천 펼침(60초·AI 추천) |
| `screenshots/34-arabian-contact.png` | 연락 탭 — 영진 ↔ 건우 톡 |
| `screenshots/35-arabian-extra.png` | 더보기 — 환율 계산기·생존 카드 |
| `screenshots/36-shop-badge-fixed.png` | 쇼핑 탭 390×844 — 부탁 배지 이중 캡슐 수정 후(헤더 `.who` 스타일 초기화) |
| `screenshots/37-shop-badge-card-fixed.png` | 쇼핑 카드 단독 — `영진 부탁` 단일 캡슐 배지·상태 토글 |

## 수정·배포
```bash
git clone https://github.com/djdufs/Dubai-.git && cd Dubai-
# index.html 수정 → main 푸시 → 1~2분 뒤 GitHub Pages 반영
git add -A && git commit -m "..." && git push origin main
```
