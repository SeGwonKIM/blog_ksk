---
title: "Dockerfile 한 장으로 실행 환경 고정하기 — 이미지·컨테이너부터 QR 코드 기능까지"
excerpt: "🗓️ 2026-12-04 · staging에서만 실패하던 사진 글자 읽기를 Dockerfile로 고쳤습니다. 이미지와 컨테이너, Dockerfile 검토 체크리스트, 레이어 캐시, exec 한 단어의 차이, 배포 흐름 변경, 그리고 같은 방법으로 QR 코드 읽기를 붙이기까지 하루치 실습을 정리했습니다."
categories:
  - 학습노트
tags:
  - Docker
  - Dockerfile
  - 컨테이너
  - CloudRun
  - tesseract
  - zbar
  - 회고
---

> 모두의연구소 「AI 서비스 인 프로덕션」 Dockerfile 단원 3~8강을 실습하며 정리한 글입니다.
> 앞 글 [내 컴퓨터에서는 되는데 서버에서는 안 돼요]({{ site.baseurl }}{% post_url 2026-12-04-works-on-my-machine-cloud-run-tesseract %})에서 이어집니다.

## 앞 글 요약: 문제는 코드가 아니라 실행 환경

실습용 AI 친구 서비스의 **사진 글자 읽기(OCR)** 가 내 PC에서는 되는데 staging에서는 500이 났습니다. 로그 한 줄이 원인을 알려 줬습니다.

```text
ERROR  tesseract 프로그램을 찾을 수 없습니다.
```

`pytesseract`는 `requirements.txt`로 설치되지만, 실제로 글자를 읽는 **tesseract는 운영체제 프로그램**입니다. 소스 배포(buildpacks)는 코드만 보고 이미지를 만들기 때문에 이 프로그램을 알 수 없었습니다.

해결 방향은 하나입니다. **이미지를 어떻게 만들지 저장소에 직접 적는 것**, 즉 Dockerfile입니다.

---

## 1. 이미지와 컨테이너

| | 이미지 | 컨테이너 |
| --- | --- | --- |
| 무엇 | 실행에 필요한 것을 묶은 **바뀌지 않는 파일** | 그 이미지를 **실행한 것** |
| 비유 | 설치 CD | 그 CD로 켠 컴퓨터 |
| Cloud Run에서 | 리비전이 가리키는 이미지 | 요청을 받는 인스턴스 |

직접 해 보니 핵심이 분명해졌습니다.

- 같은 이미지로 띄운 컨테이너 A에서 만든 파일을 컨테이너 B는 **볼 수 없습니다**.
- 컨테이너 안의 포트는 `-p 8080:8080`으로 내 PC 포트에 이어야 브라우저에서 들어갈 수 있습니다.
- 기본 실행 사용자는 `uid=0(root)`입니다. 그대로 쓰면 안 되는 이유가 다음 절에 나옵니다.

---

## 2. Dockerfile 쓰고 검토하기

완성한 Dockerfile입니다. (강의가 준 예시에서 두 군데를 고쳤습니다.)

```dockerfile
FROM python:3.13-slim-bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends tesseract-ocr tesseract-ocr-kor \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN useradd --create-home appuser
USER appuser

CMD ["sh", "-c", "exec uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8080}"]
```

### 검토 체크리스트 5가지

AI 코딩 에이전트가 Dockerfile을 써 줘도, 사람이 이 다섯 가지는 꼭 봐야 합니다.

| 확인할 것 | 안 지키면 |
| --- | --- |
| 베이스 이미지·Python 버전 **고정** (`python:latest` ❌) | 새 버전이 나오면 어제 되던 빌드가 오늘 깨짐 |
| 필요한 **시스템 패키지 설치** (tesseract, 한국어 데이터) | staging에서 본 그 500 |
| `.dockerignore`에 **`.env`** | `COPY . .`가 API 키를 이미지에 넣음 → 이미지를 받은 누구나 꺼낼 수 있음 |
| 실행 명령이 **`PORT` 환경변수** 사용 | Cloud Run이 보내는 포트와 달라 배포 실패 |
| **non-root 사용자** | 앱이 뚫리면 컨테이너 안 전부를 바꿀 수 있음 |

### 줄 순서 = 레이어 캐시

빌드는 위에서부터 내려오다가 **처음 바뀐 줄부터** 다시 만듭니다. 그래서 오래 걸리고 잘 안 바뀌는 것을 위에, 자주 바뀌는 코드를 아래에 둡니다.

| 빌드 | 결과 | 시간 |
| --- | --- | --- |
| 처음 | 전부 새로 (apt 23.8초, pip 30.0초) | 약 72초 |
| 그대로 다시 | 전부 `CACHED` | **3초** |
| README 한 줄만 수정 | `COPY . .`부터만 새로 | **4초** |

이미지 473MB 중 코드는 **233kB**였습니다. 나머지는 베이스 이미지, tesseract, 라이브러리입니다.

---

## 3. 로컬에서 컨테이너로 실행하기

```powershell
docker build -t friend-agent:local .
docker run --rm -p 8080:8080 --env-file .env -e OCR_ENABLED=true friend-agent:local
```

API 키는 **이미지에 넣지 않고 실행할 때** `--env-file`로 건넵니다. 이미지 안 파일 목록에 `.env`가 없는 것, 실행 사용자가 `appuser`인 것도 직접 확인했습니다.

![로컬 컨테이너에서 같은 일정표 사진을 읽은 입력창]({{ "/assets/images/2026-12-04-dockerfile/local-container-ocr.jpg" | relative_url }})

이번에는 내 PC에 설치한 tesseract(5.4.0)가 아니라 **이미지 안의 tesseract(5.3.0)** 가 읽었고, 결과는 같은 153자였습니다.

### `exec` 한 단어의 차이 (직접 비교)

강의 예시의 `CMD`에는 `exec`가 없어서 붙였는데, 정말 차이가 나는지 실험해 봤습니다.

| | `exec uvicorn …` | `sh -c "uvicorn …"` |
| --- | --- | --- |
| 컨테이너의 첫 프로세스(PID 1) | uvicorn | sh |
| `docker stop` 걸린 시간 | **1.7초** | **10.9초** |
| 끝난 방식 | 정상 종료 | sh가 종료 신호를 안 넘김 → 10초 뒤 **강제 종료(137)** |

Cloud Run도 인스턴스를 내릴 때 같은 종료 신호를 보냅니다. `exec`가 없으면 매번 강제 종료됩니다.

---

## 4. staging과 production에 다시 배포하기

배포 워크플로는 **옵션 하나**만 바꿨습니다.

```diff
- flags: --service-account=... --build-service-account=...
+ flags: --service-account=... --build-service-account=... --clear-base-image
```

buildpacks로 배포했던 서비스에는 "자동 베이스 이미지 업데이트" 기록이 남아 있습니다. 그래서 그대로 Dockerfile로 배포하면 멈춥니다. 이제 베이스 이미지는 Dockerfile의 `FROM`이 정합니다.

Dockerfile을 커밋하자 소스 배포가 알아서 그 파일로 빌드했습니다. 빌드 기록에서 확인할 수 있습니다.

| | 전 (buildpacks) | 후 (Dockerfile) |
| --- | --- | --- |
| Cloud Build 태그 | `r-buildpacks` | **`r-docker`** |
| 빌드 로그 | — | `Step 2/11 : RUN apt-get … tesseract-ocr tesseract-ocr-kor` |
| staging 사진 요청 | 500 | **200**, 일정 세 줄 |

![staging에서 같은 사진을 읽은 화면 (상단 테스트 환경 배너)]({{ "/assets/images/2026-12-04-dockerfile/staging-ocr-success.jpg" | relative_url }})

production은 PR 머지 뒤 **배포 승인 → 배포 완료 → 그다음에 기능 켜기** 순서로 했습니다. 기능을 먼저 켜면, tesseract가 없는 예전 이미지에서 사진 버튼이 먼저 보여 사용자가 500을 받게 됩니다.

### 세 곳 같은 결과, 그런데 이미지는 세 개

| | 로컬 컨테이너 | staging | production |
| --- | --- | --- | --- |
| 결과 | 153자 | 153자 | 153자 |
| 소스 트리 | — | `b446dcf7` | `b446dcf7` (같음) |
| 이미지 다이제스트 | `7bfc35d0…` | `ea128f5d…` | `76a861ed…` (**다름**) |

---

## 5. 컨테이너 들여다보기

### 다시 띄우면 대화가 사라진다

컨테이너에서 캐릭터와 두 마디 나눈 뒤, 컨테이너를 지우고 **같은 이미지로** 다시 띄웠습니다.

![다시 띄운 컨테이너 — 대화도 기억도 없음]({{ "/assets/images/2026-12-04-dockerfile/container-restarted-empty.jpg" | relative_url }})

대화와 기억이 모두 사라졌습니다. 대화는 컨테이너 메모리에 있었고, 컨테이너는 늘 **이미지에서 새로** 시작하기 때문입니다. Cloud Run에서 배포할 때마다 대화가 사라지는 것도 같은 이유입니다. 새 리비전은 새 컨테이너입니다.

> 덤으로 본 것: "내 이름 기억해 줘"라고 하자 모델이 기억 도구가 아니라 **약속 저장 도구**를 골랐습니다. 가짜 LLM으로 돌리는 테스트로는 잡을 수 없는, 실제 모델의 판단 실수입니다.

### 같은 Dockerfile로 두 번 빌드하면?

| 비교 | 결과 |
| --- | --- |
| 이미지 ID | ❌ 다름 |
| `pip freeze` 30줄 | ✅ 같음 |
| 시스템 패키지 159개 | ✅ 같음 |
| 레이어 10개 | 베이스 4개 + 코드 복사 1개만 같고 **6개 다름** |

설치된 버전은 같아도 빌드 중 생기는 파일과 시각이 달라서 이미지가 달라집니다. **"같은 Dockerfile" ≠ "같은 이미지"** 입니다.

---

## 6. 도전: 같은 방법으로 QR 코드 읽기 붙이기

배운 순서를 처음 보는 기능에 그대로 적용해 봤습니다. 공지나 초대장 사진 속 **QR 코드**를 읽어 입력창에 함께 넣는 기능입니다.

| | OCR | QR 코드 |
| --- | --- | --- |
| Python 라이브러리 (래퍼) | `pytesseract` | `pyzbar` |
| 운영체제 프로그램 (실제 일) | tesseract | **zbar** |
| Dockerfile에 더한 것 | `tesseract-ocr tesseract-ocr-kor` | **`libzbar0`** 한 단어 |
| 켜고 끄기 | `OCR_ENABLED` | `QR_ENABLED` (기본 꺼짐) |

![확인용 초대장 사진 — 글자와 QR 코드]({{ "/assets/images/2026-12-04-dockerfile/invite-qr.png" | relative_url }})

### 내 PC에서 먼저 겪은 "같은 종류의 문제"

`pip install pyzbar`는 바로 됐는데, 불러오는 순간 실패했습니다.

```text
FileNotFoundError: Could not find module '...\libzbar-64.dll' (or one of its dependencies)
```

윈도우용 pyzbar에 든 zbar DLL이 **Visual C++ 2013 런타임**을 요구하는데, 그게 PC에 없었습니다. "Python 라이브러리는 있는데 OS 쪽 부품이 없다"를 이번엔 내 PC에서 먼저 만난 셈입니다. `winget install Microsoft.VCRedist.2013.x64`로 해결했습니다.

`libzbar0`가 없는 이미지에 pyzbar만 넣었을 때도 확인했습니다.

```text
ImportError: Unable to find zbar shared library
```

### QR 무늬가 글자로 읽히는 문제

QR 코드는 잘 읽혔는데, tesseract가 **QR 무늬를 글자로** 읽어 입력창이 지저분해졌습니다. 그래서 QR을 찾은 자리를 흰색으로 지운 뒤 글자를 읽게 했습니다.

| | QR 자리 그대로 | QR 자리 지운 뒤 |
| --- | --- | --- |
| 글자 읽기 | `EAS] 초대장 / Seal 초대칭 Opera) / 128 20일 … hess art` | `동창회 초대장 / 12월 20일 토요일 오후 3시 / 회비 3만원, 12월 15일까지` |

### 네 곳에서 같은 결과

| | 내 PC | 로컬 컨테이너 | staging | production |
| --- | --- | --- | --- | --- |
| QR | 1개 | 1개 | 1개 | 1개 |
| 글자 | 61자 | 61자 | 61자 | 61자 |
| QR 없는 일정표 | 153자 | 153자 | 153자 | 153자 |

![staging — 입력창 끝에 붙은 [QR 코드] 줄]({{ "/assets/images/2026-12-04-dockerfile/staging-qr-input.jpg" | relative_url }})

---

## 7. 회고: 처음 예상 vs 실제

단원 첫 강에서 "로컬과 서버 사이에 다를 수 있는 것" 8가지를 적었습니다. 하루를 마치고 다시 맞춰 봤습니다.

| 처음 적은 것 | 실제로는 |
| --- | --- |
| 운영체제 (Windows vs Linux) | 결과는 같음. 윈도우 쪽에서 VC++ 런타임이 필요했던 정도 |
| **따로 설치한 프로그램** | ✅ **진짜 원인** (tesseract, 그리고 zbar) |
| Python·패키지 버전 | 3.14 / 3.13, tesseract 5.4 / 5.3 — 결과 같음 |
| 환경변수·키, 권한, 포트 | Dockerfile과 `--env-file`로 맞춤 |
| 시간대, 저장소 | 이번 문제와는 무관 |

미처 적지 못한 것도 있었습니다. 내 PC 서버를 처음 띄웠을 때 500이 났는데, 작업하던 셸이 **tesseract를 Path에 넣기 전에 열린 셸**이었기 때문입니다. 환경은 "무엇이 설치됐나"뿐 아니라 "언제 열렸나"에 따라서도 달라집니다.

### 같은 문제가 다시 생기면 확인할 순서

1. **로그의 ERROR 줄**: 화면 안내가 아니라 서버 로그
2. **빌드 기록**: Dockerfile로 빌드됐나(`r-docker`), 설치 단계가 있나
3. **Dockerfile**: apt·pip 줄에 그 패키지가 있나
4. **로컬 컨테이너에서 재현**: 같은 입력으로 같은 실패가 나나

### 아직 남은 것

| 남은 것 | 실제로 확인한 모습 |
| --- | --- |
| 이미지 이름만 보고는 커밋을 모름 | 태그가 `latest` 하나뿐. 커밋은 앱의 `/version`으로만 앎 |
| 확인한 이미지 ≠ 내보낸 이미지 | staging과 production이 같은 Dockerfile로 **따로** 빌드 |
| 저장 공간 | 8강 정리 시점에 이미지 저장소 **2.1GB**, 이미지 27개가 지우는 규칙 없이 쌓임 (그 뒤 production 배포로 하나 더) |

다음 단계는 이미지를 **한 번만** 만들어 커밋 태그를 붙이고, staging에서 확인한 그 이미지를 production에 그대로 보내는(승격) 것입니다.

---

## 정리

- 실행 환경은 이제 **Dockerfile 한 파일**에 적혀 있고, 리뷰할 수 있습니다.
- Dockerfile은 **체크리스트 5가지**로 검토합니다: 버전 고정, 시스템 패키지, `.env` 제외, `PORT`, non-root.
- 줄 순서는 **레이어 캐시**를 생각해 정하고, `CMD`에는 **`exec`** 를 붙입니다.
- 새 기능에 OS 프로그램이 필요하면 순서는 같습니다: **로컬 → Dockerfile 한 줄 → 로컬 컨테이너 → staging → production(배포 후 켜기)**.
- 그래도 **같은 Dockerfile이 같은 이미지를 보장하지는 않습니다.** 다음 과제는 "확인한 것을 그대로 내보내기"입니다.
