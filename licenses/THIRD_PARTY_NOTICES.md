# Third-party notices

NukCAD에 포함되는 외부 구성요소. 추가할 때마다 기록한다 (`npm run check:licenses`가 자동 검사).

| 이름 | 용도 | 라이선스 | 출처 |
|---|---|---|---|
| OpenCascade (replicad-opencascadejs 1.1) | 형상 커널 (WASM, 별도 파일로 로드) | LGPL-2.1 (OCCT 예외 조항 포함) | https://github.com/sgenoud/replicad · https://dev.opencascade.org |
| replicad 1.1 | OpenCascade JS 래퍼 | MIT | https://github.com/sgenoud/replicad |
| opentype.js 1.3 | 글꼴 윤곽 → 스케치 (문자 도구), replicad 의존성 | MIT | https://github.com/opentypejs/opentype.js |
| tiny-inflate, string.prototype.codepointat | opentype.js 의존성 | MIT | npm |
| flatbush, flatqueue | replicad의 공간 색인 의존성 | ISC | npm |
| three.js 0.186 | 3D 화면 | MIT | https://threejs.org |
| Tabler Icons (Paweł Kuna) | 일반 화면 아이콘 (`src/ui/icons.tsx`, 모양을 옮겨 씀) | MIT (Copyright (c) Paweł Kuna) | https://tabler.io/icons · https://github.com/tabler/tabler-icons |
| React 19, react-dom, scheduler | UI | MIT | https://react.dev |
| zustand 5 | 상태 관리 | MIT | https://github.com/pmndrs/zustand |
| fzstd 0.1 | zstd 압축 해제 (Blender 3.0+ .blend 읽기) | MIT | https://github.com/101arrowz/fzstd |
| Tauri 2 (@tauri-apps/api, 런타임) | Windows 설치형 앱 | Apache-2.0 OR MIT | https://tauri.app |
| WebLLM (@mlc-ai/web-llm 0.2.85) | "이 컴퓨터 AI" — 설치판과 웹판 (WebGPU로 작은 모델 실행, 필요할 때만 불러옴) | Apache-2.0 | https://github.com/mlc-ai/web-llm |
| TVM web runtime, web-tokenizers (WebLLM에 묶여 있음) | 모델 실행·토크나이저 | Apache-2.0 | https://github.com/apache/tvm · https://github.com/mlc-ai/tokenizers-cpp |
| loglevel 1.9 | WebLLM 의존성 | MIT | https://github.com/pimterry/loglevel |
| onnxruntime-web 1.30 (onnxruntime-common) | @depthai 부조 → 깊이: 깊이 모델 실행 (WebGPU·WebAssembly, 그 방식을 쓸 때만 워커로 불러옴) | MIT (Copyright (c) Microsoft Corporation) | https://github.com/microsoft/onnxruntime |
| protobufjs 7 (@protobufjs/*), flatbuffers, long, guid-typescript, platform | onnxruntime-web 의존성 | BSD-3-Clause · Apache-2.0 · Apache-2.0 · ISC · MIT | npm |
| Pretendard 1.3.9 (길형진) | 화면 글꼴 — 메뉴·창·글자 전체 (`src/ui/fonts/`, 작가가 배포한 부분 집합 woff2 4개: Regular·Medium·SemiBold·Bold, 고치지 않음, 합계 1.03 MB) | SIL OFL 1.1 (예약 글꼴 이름 "Pretendard") | https://github.com/orioncactus/pretendard · npm `pretendard@1.3.9` `dist/web/static/woff2-subset/` |
| Pretendard Regular 1.3.9 (길형진) | 문자 도구의 기본 글꼴 — 글자 윤곽 (`src/tools/fonts/Pretendard-Regular.otf`, 작가가 배포한 OTF 하나, 고치지 않음, 1.50 MB) | SIL OFL 1.1 (예약 글꼴 이름 "Pretendard") | https://github.com/orioncactus/pretendard (태그 v1.3.9 `packages/pretendard/dist/public/static/`) |
| GNU LibreDWG 0.14 (`dwg2dxf.exe`, `libredwg-0.dll`) | @dwg 설치판의 DWG → DXF 변환기 — 별도 실행 파일, 고치지 않음 (웹판에는 없음) | GPL-3.0-or-later (Copyright (C) Free Software Foundation, Inc.) | https://www.gnu.org/software/libredwg/ · https://github.com/LibreDWG/libredwg/releases/tag/0.14 |
| Microsoft Visual C++ 2015-2022 런타임 14.x (`vcruntime140.dll`, `vcruntime140_1.dll`, `msvcp140.dll`) | @vcrt 설치판의 `vcrt\` — 큰 AI(llama-server)가 쓰는 C++ 런타임, 고치지 않음 (웹판에는 없음) | Microsoft Visual Studio 라이선스의 재배포 가능 코드(Distributable Code, Copyright (c) Microsoft Corporation) | https://learn.microsoft.com/cpp/windows/redistributing-visual-cpp-files |

- **아이콘**: 일반 화면 아이콘(파일, 편집, 화살표, 도움말 등)은 Tabler Icons의 모양을 `src/ui/icons.tsx`에 옮겨 쓴다 (MIT, Copyright (c) Paweł Kuna, https://tabler.io/icons). 그 밖의 CAD 아이콘, 앱 아이콘, 시작 화면 그림은 NukCAD에서 직접 그린 것이다. 라이선스 전문: `licenses/Tabler-Icons-MIT.txt`.
- **@menufont 화면 글꼴 Pretendard**: 작가가 npm 패키지에 넣어 배포한 부분 집합 파일(KS X 1001 한글과 상용 한글 2,780자, 라틴 문자, 숫자, 기호)을 그대로 쓴다. 파일을 고치거나 다시 부분 집합으로 만들지 않으므로 예약 글꼴 이름을 그대로 쓸 수 있다. 글꼴만 따로 팔지 않는다. 라이선스 전문: `licenses/Pretendard-OFL-1.1.txt` (원본 `src/ui/fonts/Pretendard-OFL.txt`).
- **@batchfont 문자 도구의 기본 글꼴 Pretendard Regular**: 글자 윤곽을 만드는 문자 도구가 글꼴 목록에 "Pretendard"로 늘 보여 주는 글꼴이다 (`src/tools/fonts/Pretendard-Regular.otf`, 1,574,352 바이트, SHA-256 `3ffbacde6ab8411f1d2db54bb9b1f0b3ee2a738932033722cf0388c06aed1c93`). 작가가 공식 저장소의 v1.3.9 태그에 올린 파일(`packages/pretendard/dist/public/static/Pretendard-Regular.otf`)을 고치지 않고 그대로 넣었으므로 예약 글꼴 이름을 그대로 쓴다. 글꼴만 따로 팔지 않는다. 라이선스 전문은 화면 글꼴과 같은 `licenses/Pretendard-OFL-1.1.txt`.
- **상표**: DWG는 Autodesk, Inc.의 상표이고 Blender는 Blender Foundation의 상표입니다. NukCAD는 이 회사·단체와 관계가 없습니다.
- 파일 읽기(SAT/SAB, 123dx, DXF 3D 솔리드, .blend, 3MF, STL, OBJ)는 공개된 형식 설명과 파일 자체의 구조 정보로 NukCAD가 직접 작성했다. 다른 프로그램의 코드는 쓰지 않았다.
- **@dwg DWG 변환기 GNU LibreDWG 0.14 (GPL-3.0-or-later)**: 설치판의 설치 폴더 `libredwg\`에 GNU LibreDWG의 `dwg2dxf.exe`(335,290 바이트, SHA-256 `955f5f2855bc0c5a8bd7a93424ea259ab14405799638b889b2b3c5918c529e3e`)와 `libredwg-0.dll`(31,171,427 바이트, SHA-256 `cc86e25e755ac225eadc839eaa232c2f2233c7a1b60fcd77b2cd1915761aef12`)이 함께 들어 있다. 공식 배포 묶음 `libredwg-0.14-win64.zip`(SHA-256 `1ad7e15344d20b3426c3435b078d82fb84b35062815946b2cca9c5fc9810fea8`, `src/core/libredwg.json`)에서 이 두 파일만 꺼내 고치지 않고 그대로 넣었다. 저작권: Copyright (C) Free Software Foundation, Inc. 와 LibreDWG 기여자.
  - NukCAD는 DWG를 가져올 때 이 프로그램을 **별도 프로세스로 실행**해 DXF 파일을 받는다 (`src-tauri/src/dwg.rs`). NukCAD의 코드와 합치거나 링크하지 않고, 불러들이지도 않는다.
  - 이 두 파일에는 NukCAD 이용약관이 아니라 GNU General Public License 버전 3(또는 그 뒤 버전)이 적용된다. 그 라이선스에 따라 복제·수정·재배포할 수 있고 보증은 없다. 라이선스 전문: `licenses/LibreDWG-GPL-3.0.txt` (설치 폴더 `libredwg\COPYING`과 같은 글, 소스 묶음의 `COPYING`). 같은 폴더의 `NukCAD-NOTICE.txt`에 이 고지를 한국어·영어로 적어 둔다.
  - **소스 코드**: 이 판과 같은 소스 묶음 `libredwg-0.14.tar.xz`(11,108,920 바이트, SHA-256 `62ebb73b984f865960f20ed26619ea5f8789d5e3fd088fa40a2598384da81275`)를 NukCAD 설치 파일과 같은 릴리스에 함께 올린다 — https://github.com/Nukcanon/nukcad-web/releases . 학교용 AI 묶음(USB, `tools/make-offline-bundle.ps1`)에도 설치 프로그램 옆에 같은 파일을 넣는다. 원본은 https://github.com/LibreDWG/libredwg/releases/tag/0.14 에 있다.
  - git에는 넣지 않고 빌드 전에 `npm run fetch-libredwg`가 고정 주소에서 받아 크기와 SHA-256을 확인한다. **웹판에는 포함하지 않는다.**
- **@vcrt Microsoft Visual C++ 런타임**: 설치판의 설치 폴더 `vcrt\`에 Microsoft의 `vcruntime140.dll`, `vcruntime140_1.dll`, `msvcp140.dll`(x64, 14.x)이 들어 있다. 빌드 PC의 Visual Studio 재배포 폴더(`VC\Redist\MSVC\<버전>\x64\Microsoft.VC14x.CRT`)나 Microsoft Visual C++ 재배포 패키지가 설치한 같은 파일(System32) 가운데 가장 새 판을 고치지 않고 그대로 복사했다(Microsoft 서명 확인, Microsoft가 재배포 가능 파일로 정한 것). NukCAD 앱이 아니라 큰 AI 실행 파일(llama.cpp `llama-server`)이 쓰며, 앱이 실행 직전에 `llama-server.exe` 옆에 복사해 VC++ 재배포 패키지가 없는 PC에서도 관리자 권한 없이 실행되게 한다. 저작권: Copyright (c) Microsoft Corporation. 이 파일들에는 NukCAD 이용약관이 아니라 Microsoft Visual Studio 라이선스 조건이 적용된다(NukCAD와 함께만 배포, 고치지 않음). git에는 넣지 않고 빌드 전에 `npm run fetch-vcrt`가 복사한다. **웹판에는 포함하지 않는다.**
- ODA File Converter는 NukCAD에 들어 있지 않다. 사용자가 따로 설치해 둔 PC에서만, DWG 안의 3D 솔리드까지 가져오도록 그것을 먼저 호출한다. ODA 안내에 따르면 이 변환기는 무료로 내려받을 수 있지만 ODA 회원이 아니면 비상업 용도로만 쓸 수 있다.
- **OpenCascade (LGPL-2.1)**: replicad-opencascadejs 1.1에 든 OpenCascade Technology의 WebAssembly 빌드(`replicad_single.wasm`)를 쓴다. 이 파일은 프로그램 코드와 합치지 않은 별도 파일이며, 같은 인터페이스의 호환 빌드로 교체할 수 있다. 소스 코드는 https://dev.opencascade.org (OpenCascade)와 https://github.com/sgenoud/replicad (WebAssembly 빌드)에서 받을 수 있다. LGPL 전문: `licenses/OpenCascade-LGPL-2.1.txt`.
- WebLLM 라이선스 전문: `licenses/web-llm-Apache-2.0.txt`.
- **설치판의 Rust 부품** (Tauri와 그 의존성, `src-tauri/Cargo.lock`의 414개): 이름·버전·라이선스는 `licenses/RUST_CRATES.md` (저장소의 `docs/RUST_CRATES.md`)에 있다. 대부분 MIT 또는 Apache-2.0이며, MPL-2.0(cssparser, cssparser-macros, dtoa-short, option-ext, selectors)과 Unicode-3.0, Apache-2.0 WITH LLVM-exception인 부품도 있다. 모두 고치지 않고 그대로 쓰며, 원본(MPL-2.0 부품의 소스 포함)은 목록의 이름·버전으로 https://crates.io 에서 받을 수 있다. 저작권·라이선스 고지 전문: 프로그램에 실제로 컴파일되어 들어가는 부품(Windows용 일반 의존성, 빌드 도구·컴파일러 플러그인 제외)의 LICENSE·COPYING·COPYRIGHT·NOTICE 파일을 `node scripts/rust-notices.mjs`가 cargo 레지스트리에서 모아 세 파일로 만든다(같은 글은 한 번만 싣고 위에 부품 이름을 적음) — MIT·BSD·Apache-2.0 등은 `licenses/Rust-crates-notices.txt`(표준 Apache-2.0 본문은 끝에 한 번), Unicode-3.0 부품(ICU4X의 icu_*·zerovec 등)은 `licenses/Rust-crates-Unicode-3.0.txt`(각 부품의 LICENSE 파일, 저작권 고지 포함), MPL-2.0 부품은 `licenses/Rust-crates-MPL-2.0.txt`(부품의 LICENSE 파일, mozilla.org의 공식 본문과 같음).
  - 과제 서버 「서버 코드」 등록(SPAKE2)에는 spake2·hkdf·hmac·rand_core(MIT OR Apache-2.0)와 curve25519-dalek(BSD-3-Clause, Copyright (c) 2016-2021 isis agora lovecruft, Henry de Valence), subtle(BSD-3-Clause, Copyright (c) 2016-2024 Isis Agora Lovecruft, Henry de Valence)을 쓴다. 이 부품들도 위 목록에 있다.
- **AI 모델은 NukCAD에 포함하지 않는다.** 사용자가 설정에서 "내려받기"를 누를 때 Hugging Face(mlc-ai 변환본)에서 받아 이 PC의 앱 캐시에 저장한다. 쓰는 모델은 Apache-2.0인 것만 고른다 (`src/ai/localModels.ts`):
  - Qwen2.5-1.5B-Instruct (Alibaba Qwen, Apache-2.0) — https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct · 변환본 https://huggingface.co/mlc-ai/Qwen2.5-1.5B-Instruct-q4f16_1-MLC
  - Qwen2.5-0.5B-Instruct (Alibaba Qwen, Apache-2.0) — https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct · 변환본 https://huggingface.co/mlc-ai/Qwen2.5-0.5B-Instruct-q4f16_1-MLC
  - Qwen3-4B (Alibaba Qwen, Apache-2.0) — https://huggingface.co/Qwen/Qwen3-4B · 변환본 https://huggingface.co/mlc-ai/Qwen3-4B-q4f16_1-MLC
  - Qwen2.5-7B-Instruct (Alibaba Qwen, Apache-2.0) — https://huggingface.co/Qwen/Qwen2.5-7B-Instruct · 변환본 https://huggingface.co/mlc-ai/Qwen2.5-7B-Instruct-q4f16_1-MLC
  - (@safety) 안전 검사 AI: Qwen3Guard-Gen-0.6B (Alibaba Qwen, Apache-2.0) — https://huggingface.co/Qwen/Qwen3Guard-Gen-0.6B (커밋 fada3b2f) · MLC 변환본(q4f16_1, NukCAD 쪽에서 변환해 공개) https://huggingface.co/Cwkisgo/Qwen3Guard-Gen-0.6B-q4f16_1-MLC · 설치판용 GGUF(Q8_0, 아직 앱에서 안 씀) https://huggingface.co/Cwkisgo/Qwen3Guard-Gen-0.6B-GGUF. 두 저장소 모두 원본 LICENSE(Apache-2.0, Copyright 2024 Alibaba Cloud) 사본과 변경 고지·원본 인용 문구를 모델 카드에 둠(docs/AI_SAFETY.md). WebGPU 라이브러리는 같은 구조인 Qwen3-0.6B의 것을 씀.
  - 웹판도 같은 모델을 같은 곳에서 받아 브라우저 저장소(Cache Storage)와, 학생이 고르면 학생 PC의 폴더에 둔다 (docs/WEB_AI.md). 배포물에는 넣지 않는다.
  - 넣지 않은 모델: Llama 3.2(커뮤니티 라이선스·이용 정책), Gemma 1~3(Gemma 이용 약관·금지 용도 정책 전달 의무. 설치판의 Gemma 4는 Apache-2.0이라 해당 없음, 아래 @bigai), SmolLM2(한국어 거의 못 함).
  - 모델별 GPU 라이브러리(.wasm)는 WebLLM 기본 설정대로 https://github.com/mlc-ai/binary-mlc-llm-libs 에서 받는다 (MLC-LLM(Apache-2.0)로 만든 빌드 결과물. 저장소에 별도 라이선스 파일은 없음 — 배포물에 포함하지 않고 실행할 때만 받는다).
  - Qwen2.5-3B 등 자체·연구용 라이선스 모델은 쓰지 않는다.
- **@depthai 부조 → 깊이의 깊이 모델**: Depth Anything V2 Small (Yang et al. 2024, Apache-2.0 — 원본 https://huggingface.co/depth-anything/Depth-Anything-V2-Small, 모델 카드 `license: apache-2.0`). ONNX fp16 변환본 https://huggingface.co/onnx-community/depth-anything-v2-small (Apache-2.0) 리비전 `4472b7362082ad9968fee890ca0f1e5aca36b93d`의 `onnx/model_fp16.onnx` (49,642,442 바이트, SHA-256 `2df6223f206b5164e21f664ace61dabeb9bb6a49b8b5a3e00510b4807d0f5b04`, `src/core/depthModel.json`). 고치지 않고 그대로 쓴다.
  - **설치판에는 포함한다** (`src-tauri/tauri.conf.json` bundle.resources → 설치 폴더 `models\`). git에는 넣지 않고 빌드 전에 `npm run fetch-models`가 고정 주소에서 받아 SHA-256을 확인한다. 라이선스 전문: `licenses/Depth-Anything-V2-Small-Apache-2.0.txt`.
  - **웹판에는 포함하지 않는다.** 사용자가 받기를 누를 때 같은 주소에서 받아 확인한 뒤 브라우저 저장소(Cache Storage)에 둔다.
  - Depth Anything V2 Base·Large는 CC-BY-NC-4.0(비상업)이라 쓰지 않는다.
  - onnxruntime-web 라이선스 전문: `licenses/onnxruntime-web-MIT.txt` (패키지에 LICENSE 파일이 없어 빌드가 MIT 전문을 적는다).
- **small-1 도움말 쪽 검색 모델**: IBM Granite Embedding 107M Multilingual (`ibm-granite/granite-embedding-107m-multilingual`, Apache-2.0 — 원본 https://huggingface.co/ibm-granite/granite-embedding-107m-multilingual, 모델 카드 `license: apache-2.0`, Copyright IBM Corp.). **NukCAD가 고친 판이다**: NukCAD 도움말 쪽 검색용으로 미세 조정(학습 질문은 NukCAD가 만든 것)하고, ONNX로 바꾼 뒤 가중치를 줄였다(낱말 임베딩 int8 행별 배율, 인코더 층 fp16; `train/ai/small/export_onnx.py`). 파일 세 개(`src/ai/small/smallModel.json`, id `nukcad-small-help-2`): 인코더 `nukcad-small-help-2-enc.onnx`(22,271,797 바이트, SHA-256 `01b3134ec7d25159c40391020a95eba28e96404ddfbc6363d4513fb721fbc911`), 낱말 벡터 `nukcad-small-help-2-emb.bin`(97,000,796 바이트, `cdb65a72637920aaec4756dcbfe1f5a2ceb58bf0ac23f3ca983aea8b9baa0171`), 토크나이저 `nukcad-small-help-2-tok.bin`(5,068,933 바이트, `bc1ff964dd9d56fc59d8a4ad914d94602fbc0206df925e4e6fac55ae03280825`). 토크나이저 읽기(`src/ai/small/tokenizer.ts`)는 NukCAD가 직접 짠 코드다.
  - **설치판에는 포함한다** (`src-tauri/tauri.conf.json` bundle.resources → 설치 폴더 `models\`). git에는 넣지 않고 빌드 전에 `npm run fetch-models`가 받아(또는 아직 올리지 않았으면 `NUKCAD_SMALL_DIR`에서 복사해) SHA-256을 확인한다. 라이선스 전문: `licenses/Granite-Embedding-107M-Multilingual-Apache-2.0.txt`.
  - **웹판에는 포함하지 않는다.** 올린 주소가 정해지면 처음 질문할 때 받아 확인한 뒤 브라우저 저장소(Cache Storage)에 둔다. 도움말 쪽 색인(`public/ai/small/helpvec-*.bin`, `helpmeta.json`)은 이 모델로 NukCAD 도움말에서 만든 NukCAD 자료다.
- **@bigai 설치판 큰 AI(CPU)** (`src/ai/nativeModels.ts`, docs/BIG_AI.md): 아래 파일도 NukCAD에 포함하지 않는다. 사용자가 고르고 "내려받기"를 누를 때 공식 출처에서 받아 `%APPDATA%\com.nukcanon.nukcad\bigai\`에 두고, 받은 뒤 SHA-256을 확인한다.
  - llama.cpp b11433 `llama-server` (CPU x64 빌드, MIT, ggml-org) — https://github.com/ggml-org/llama.cpp/releases/tag/b11433. 압축 파일 안의 LICENSE를 그대로 둔다.
  - Gemma 4 E2B / E4B instruct, Q4_0 GGUF (Google, Apache-2.0 — 라이선스 본문 https://ai.google.dev/gemma/apache_2 는 표준 Apache License 2.0) — 변환본 https://huggingface.co/ggml-org (llama.cpp 팀). Gemma 1~3과 달리 Gemma 이용 약관이 아니다.

- **@nukesound 재난 시뮬레이션 폭발 소리** (`public/sounds/nuke-blast.mp3`): Pixabay의 소리 네 개를 섞고 다듬어 만든 파일 하나. Pixabay Content License(https://pixabay.com/service/license-summary/)로 무료 사용(앱 안에 넣어 쓰는 것 허용, 소리만 따로 재배포·판매 금지, 출처 표시 의무 없음). CC0는 아니다.
  - soumages — "Nuke" (pixabay 333673)
  - SingularitysMarauder — "Distant Explosion" (pixabay 199372)
  - DavidDumaisAudio — "Large Underwater Explosion" (pixabay 190270)
  - u_xg7ssi08yr — "Bomb Explosion 1" (pixabay 381972)