# 추억의 KTF 게임 (붕어빵타이쿤3 · 놈투) — 모바일 웹 실행판

This project is based on [wie](https://github.com/dlunch/wie), created by Inseok Lee.

옛 KTF 피처폰용 `붕어빵타이쿤3`(컴투스, 2006)과 `놈투`(게임빌, 2005)를 모바일 브라우저에서 전체화면으로 실행하는 페이지입니다.
첫 화면(`index.html`)에서 게임을 고르면 `bungeoppang3/`, `nomtu/` 로 들어갑니다.
두 게임 모두 원본 jar 안에 ARM 기계어(`client.bin…`, WIPI)가 들어 있어서,
오픈소스 에뮬레이터 wie 를 WebAssembly 로 빌드해 그 위에서 원본 그대로 실행합니다.

## 폴더

| 경로 | 내용 |
|---|---|
| `dist/` | **배포용 결과물** (이 폴더 통째로 웹서버에 올리면 됨, `index.html` = 게임 고르기) |
| `web-src/` | 페이지 소스. `index.html`+`select.css` = 게임 고르기, `game.ts`·`game.css` = 두 게임 공통 실행 코드, `bungeoppang3/`·`nomtu/` = 게임별 페이지(`index.html`, `game.zip`=원본 게임 묶음, `icon.png`, `manifest.webmanifest`) |
| `wie/` | wie 소스 + 빌드 설정 `webpack.game.config.ts`. 수정 2곳: `wie-backend/src/system/event_queue.rs` 에 `"CALL"` 키 추가, `wie-midp/.../lcdui/image.rs` 에서 `Image.createImage("/x.png")` 의 앞 `/` 를 떼고 찾기(MIDP 규격상 앞 `/` = 루트 기준. 안 떼면 놈투가 그림을 못 찾아 멈춤) |
| `tools/` | wasm-bindgen 0.2.129 실행 파일 |

## 실행 조건

- **HTTPS 로 올려야 소리가 납니다** (오디오 워클릿은 보안 컨텍스트 필요). 화면·조작은 http 에서도 동작.
- 안드로이드 크롬: "전체화면으로 시작" 버튼으로 전체화면 진입.
- 아이폰 Safari 는 웹페이지 전체화면 기능이 없음 → 전체화면 조건 없이 [시작]으로 바로 실행. 시작 화면에 '홈 화면에 추가' 안내 상자 표시(추가 후 아이콘 실행 시 주소창 없이 실행). 판별: `document.fullscreenEnabled`/`webkitFullscreenEnabled` 와 requestFullscreen 함수가 모두 있어야 전체화면 지원으로 봄.
- Safari 엔진 시험: Playwright WebKit(아이폰 13 화면, 전체화면 API 제거)으로 시작·튜토리얼 건너뛰기·터치·판매/굽기 버튼 확인.
- 전체화면이 풀리면(뒤로가기 제스처 등) 게임이 멈추고 일시정지 화면이 뜸. "전체화면하기" → "계속하기".
- 저장 데이터는 브라우저 IndexedDB 에 남음.

## 기기 고유값 · 진행 기록 보관 (두 게임 공통)

- 브라우저는 실제 기기 번호(IMEI·전화번호)를 읽을 수 없어서, 처음 켤 때 무작위 고유값(UUID)을 만들어 이 기기 브라우저에 보관한다(localStorage `wipi.deviceId` + IndexedDB `wipi_backup/kv` 두 곳, 한쪽이 지워지면 다른 쪽에서 되살림).
- 게임 진행 기록을 20초마다·일시정지·페이지 닫을 때 이 고유값 이름의 백업으로 복사한다(`wipi.backup.<게임>.<고유값>` + `wipi_backup/kv` 의 `backup:<게임>:<고유값>`).
  - 파일 저장(붕어빵, WIPI-C): IndexedDB `wie_filesystem/files` 키 `[PID, 파일명]`
  - 자바 RecordStore(놈투): IndexedDB `wie_<PID>` (같은 이름 저장소)
- 다음에 켤 때 게임 원본 저장소가 비어 있고 백업이 있으면 게임 시작 전에 자동으로 되살린다(시작 화면에 "보관된 기록을 다시 불러옴" 표시). `navigator.storage.persist()` 로 브라우저가 공간 부족 때 지우지 않게 요청.
- 시작·일시정지 화면 아래에 `기기 고유값 앞 8자리 · 기록 보관 시각` 표시.
- 한계: 같은 기기라도 다른 브라우저, 아이폰 Safari 와 홈 화면 아이콘은 저장소가 따로라 기록이 공유되지 않음(서버 없이 불가).
- 시험: 기록을 만든 뒤 원본 저장소(`wie_filesystem`, `wie_PD001896`)를 지우고 다시 켜서 값이 같게 되살아나는 것 확인(두 게임 모두).

## 놈투 조작

| 동작 | 게임 키 |
|---|---|
| 화면 터치 | OK (닿는 순간 누름·뗄 때 뗌, 타이밍 게임이라 지연 없음) |
| 밀기 ↑↓←→ | 방향키 (메뉴) |
| 두 손가락 터치 | # (게임 중 메뉴 열기/닫기, 250ms 누름) |

놈투 화면은 176×220 이라 게임 묶음의 `__adf__` 에 `DisplaySize:176*220` 한 줄을 넣었다(원본 파일은 그대로). 아이콘(`big.icon`)이 SAF 형식이라 타이틀 로고를 잘라 `icon.png` 로 만듦.

화면 속도: 놈투는 게임 스스로 한 장면을 100ms(초당 10장)로 맞추는 게임이다(장면마다 약 90ms 대기). 처음엔 에뮬레이터를 화면 새로고침(약 16ms)마다만 돌려서 대기가 끝나도 늦게 깨어나 장면당 약 122ms(초당 8.5장, 게임 속도도 약 15% 느림)였다. `game.ts` 에서 4ms 타이머와 화면 새로고침 중 먼저 오는 쪽으로 돌리게 바꿔 장면당 약 105ms(초당 약 9.5장)가 됐다. 타이머만 쓰면 터치하는 순간 브라우저가 타이머를 늦춰 그 장면만 170~210ms 로 늘어나서 둘을 함께 건다. 초당 10장보다 더 늘리려면 게임 속도 자체가 빨라지거나(시간 배속) 장면을 섞어 잔상이 생겨서 하지 않았다.

## 붕어빵타이쿤3 터치 조작 (화면에 버튼 없음)

| 동작 | 게임 키 |
|---|---|
| 굽기 화면의 빵틀 칸 터치 | 그 칸의 숫자키 (1~9, *, 0, #) |
| 굽기 화면의 빨간 펌프 터치 | OK (화력 강화) |
| 굽기 화면 아래 [판매] 버튼 | ↑ (판매 화면으로) |
| 판매 화면 아래 [굽기] 버튼 | ↓ (굽기 화면으로) |
| 판매 화면 아래 [1개/2개/3개 주기] 버튼 | 1·2·3 키 |
| 판매 화면 왼쪽 위 '통화' 글씨판·물고기 동그라미 터치 (통화 표시가 떴을 때만) | 통화(CALL) |
| 그 밖의 곳 터치 | OK |
| 밀기 ↑↓←→ | 방향키 (누르고 있으면 반복) |
| 두 손가락 터치 | 취소(CLR) — 게임 메뉴/이전 |
| 길게 누르기(0.6초) | 통화(CALL) — 아이템 |

통화 표시 판별: 판매 화면에서 x 7~36, y 62~88 안에 글씨판 노란색(255,255,0 / 255,219,0 / 222,146,0)이 200점 이상. 누르는 범위는 x 0~50, y 14~92.

판매 화면 판별: 쟁반 윗 테두리(y=286)가 보이고 가장자리 배경 (3,110)=(181,255,255), (3,125)=(107,182,173), (236,125)=(255,219,255) 중 2곳 이상 일치.

굽기 화면 판별: 게임 화면(240×320)의 빵틀 테두리 픽셀(색 74,73,82; 왼쪽 x=34 는 y=100 만, 오른쪽 x=213, 위 y=88, 아래 y=261)이 모두 보이면 굽기 화면. 왼쪽 테두리 아래쪽은 펌프 손잡이가 덮어서 제외. 버튼 줄은 같은 판별이 연속 3번(6프레임 간격) 나와야 바뀜.

## 튜토리얼 건너뛰기

게임에 튜토리얼 끄기 설정이 없고 저장 파일은 암호화돼 있어서, 튜토리얼이 한 번 시작된 직후(진행 기록 없음)의 저장 파일 4개(`web-src/bungeoppang3/tutorial-skip.json`, base64)를
IndexedDB `wie_filesystem/files` 키 `["PD004489", 파일명]`에 써 넣고 시작한다(`web-src/bungeoppang3/tutorial-skip.json`). 이 기기의 기존 기록은 덮어씀. 한 번 쓰면 버튼은 숨김(localStorage `bungeoppang3.tutorialSkipped`).
튜토리얼 없이 시작하면 쟁반에 붕어빵 5개가 들어 있는데, 저장 파일 3종(처음/완료/혼합) 모두 같아서 게임의 기본 시작 재고로 판단.

## 다시 빌드

```powershell
cd wie
cargo build -p wie-web --target wasm32-unknown-unknown --profile web
..\tools\wasm-bindgen-0.2.129-x86_64-pc-windows-msvc\wasm-bindgen.exe --target bundler --remove-name-section --out-dir wie-web/pkg --out-name wie_web target/wasm32-unknown-unknown/web/wie_web.wasm
node node_modules/webpack-cli/bin/cli.js --config webpack.game.config.ts
```
