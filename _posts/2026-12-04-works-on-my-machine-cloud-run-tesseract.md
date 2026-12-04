---
title: "내 컴퓨터에서는 되는데 서버에서는 안 돼요 — Cloud Run에서 사진 글자 읽기가 실패한 이유"
excerpt: "🗓️ 2026-12-04 · CI도 통과하고 배포도 성공했는데 staging에서만 사진 글자 읽기(OCR)가 실패했습니다. 로그 한 줄에서 원인을 찾고, 소스 배포(buildpacks)가 무엇을 넣어 주고 무엇을 빼먹는지 정리했습니다."
categories:
  - 학습노트
tags:
  - CloudRun
  - buildpacks
  - Dockerfile
  - tesseract
  - OCR
  - staging
  - 트러블슈팅
---

> 모두의연구소 「AI 서비스 인 프로덕션」 Dockerfile 단원 1~2강을 실습하며 정리한 글입니다.

## 상황: 코드는 똑같은데 서버에서만 실패

실습용 AI 친구 에이전트 서비스에 **사진 속 글자 읽기(OCR)** 기능이 있습니다. 동아리 일정표 사진을 보내면 글자를 읽어 입력창에 넣어 주고, 그 일정을 약속으로 저장하는 기능입니다.

- 코드는 이미 PR로 들어와 **CI 테스트를 통과**했고
- 파이프라인을 따라 **staging과 production에 배포**까지 끝난 상태
- 다만 환경변수 `OCR_ENABLED` 기본값이 꺼짐이라 아직 아무도 못 씀

그런데 staging에서 켜고 사진을 보내면 실패합니다. **코드는 한 글자도 다르지 않은데** 말이죠.

---

## 1. 먼저 지금 상태를 읽기만 하기

아무것도 바꾸지 않고 지금 상태부터 확인했습니다.

| 확인한 것 | 결과 |
| --- | --- |
| OCR 코드 (`app/ocr.py`, `/api/ocr`) | 있음 |
| `OCR_ENABLED` 기본값 | `False` |
| staging / production 의 `ocr_enabled` | 둘 다 `False` |
| 배포 방식 | GitHub Actions `deploy-cloudrun` 의 `source: .` (소스 배포) |
| Cloud Build 기록 | 태그 `r-buildpacks`, 빌더 `google-24-full/builder/universal` |
| Dockerfile | **없음** (`Procfile` 만 있음) |

지금은 **이미지에 무엇을 넣을지 내가 아니라 buildpacks가 정하는** 상태입니다.

## 2. staging에서만 기능 켜기

production은 건드리지 않고 staging 서비스에 환경변수 하나만 추가했습니다.

```bash
gcloud run services update friend-agent-staging \
  --region us-central1 --update-env-vars OCR_ENABLED=true
```

**`--set-env-vars`가 아니라 `--update-env-vars`** 를 써야 합니다. `--set-env-vars`는 기존 환경변수를 통째로 갈아 끼워서 `ENV` 같은 값이 사라집니다.

| | 변경 전 | 변경 후 |
| --- | --- | --- |
| staging 환경변수 | `ENV`, `LLM_API_KEY`(시크릿), `COMMIT_SHA` | 여기에 **`OCR_ENABLED`** 추가 |
| production 환경변수 | 그대로 | 그대로 |

새 리비전이 만들어지고, 입력창 왼쪽에 📷 버튼이 생겼습니다.

![staging 화면 입력창 왼쪽에 생긴 사진 버튼]({{ "/assets/images/2026-12-04-ocr/staging-photo-button.jpg" | relative_url }})

## 3. 같은 사진을 보내 보면

샘플 일정표 사진을 보냈더니 이렇게 돌아왔습니다.

```text
POST /api/ocr  →  HTTP 500
{"detail":"사진에서 글자를 읽는 프로그램이 서버에 없습니다."}
```

화면에는 알림창으로 안내가 뜹니다. (캡처하려고 알림창 내용을 화면 위에 띄워 두었습니다.)

![사진에서 글자를 읽지 못했어요: 사진에서 글자를 읽는 프로그램이 서버에 없습니다]({{ "/assets/images/2026-12-04-ocr/staging-ocr-failed.jpg" | relative_url }})

## 4. 로그에서 원인 찾기

화면 안내는 결과만 말해 줍니다. Cloud Run 로그에서 같은 시각의 오류 줄을 봤습니다.

```bash
gcloud logging read 'resource.type="cloud_run_revision"
  AND resource.labels.service_name="friend-agent-staging"
  AND severity>=WARNING' --limit 20
```

```text
13:41:13  ERROR  POST 500 /api/ocr
13:41:14  ERROR  tesseract 프로그램을 찾을 수 없습니다. 실행 환경에 tesseract 가 설치되어 있지 않습니다.
```

사진을 보낼 때마다 **요청 500 + "tesseract를 찾을 수 없다"** 가 한 쌍씩 남았습니다.

---

## 5. 왜 이런 일이 생겼나

핵심은 **pytesseract ≠ tesseract** 입니다.

| | 정체 | 누가 설치하나 |
| --- | --- | --- |
| `pytesseract` | Python 라이브러리 (껍데기, wrapper) | `requirements.txt` → buildpacks 가 설치 ✅ |
| `tesseract` | 실제로 글자를 읽는 **운영체제 프로그램** + 한국어 데이터 | 저장소 어디에도 안 적혀 있음 → **설치 안 됨** ❌ |

buildpacks는 `.python-version`을 보고 Python을 준비하고, `requirements.txt`를 보고 라이브러리를 설치합니다. 하지만 **운영체제에 따로 깔아야 하는 프로그램은 알 방법이 없습니다.** 내 노트북에 tesseract를 설치한 기록은 내 노트북에만 남고 저장소로 들어가지 않으니까요.

### 배포는 왜 "성공"이었을까?

앱은 **시작할 때가 아니라 사진 요청을 처리할 때** tesseract를 부릅니다. 그래서 서비스는 정상으로 떴고 대화 같은 다른 기능도 멀쩡했습니다. 사진 요청이 들어온 순간에만 실패합니다.

### CI는 왜 못 잡았을까?

1. OCR 테스트는 "기능이 꺼져 있으면 요청을 거절하는지"만 확인합니다.
2. 테스트가 도는 GitHub 러너와 staging 이미지는 **서로 다른 실행 환경**입니다. 러너에서 통과했다고 staging 이미지에 tesseract가 있다는 뜻은 아닙니다.

## 6. 로컬과 서버 사이에 다를 수 있는 것

강의 시작 질문("같은 코드가 로컬과 서버에서 다르게 동작한다면 무엇이 다를까?")에 적은 제 답입니다.

1. 운영체제 (내 PC는 Windows, 서버는 Linux 컨테이너)
2. 따로 설치한 프로그램 (tesseract 같은 시스템 패키지, 글꼴, 언어 데이터)
3. Python과 패키지 버전
4. 환경변수·시크릿·기능 스위치 (`OCR_ENABLED`, API 키)
5. 시간대·로케일 (지난 실습에서 본 KST와 UTC 차이)
6. 파일 경로와 쓰기 권한, 실행 사용자
7. 포트·네트워크, 메모리·CPU 제한
8. 저장소 (서버는 메모리 저장이라 재배포하면 사라짐)

이번 실패는 이 중 **2번**이었습니다.

---

## 정리

- **"코드가 같다" ≠ "실행 환경이 같다"**
- 소스 배포(buildpacks)는 편하지만, `requirements.txt`에 적을 수 없는 **시스템 패키지는 빠집니다.**
- 실행 환경을 내가 정하려면 이미지 만드는 방법 자체를 저장소에 적어야 합니다. 그게 **Dockerfile**입니다.

다음 글에서는 이미지와 컨테이너를 직접 다뤄 보고, tesseract를 설치하는 Dockerfile을 써서 로컬과 서버에서 같은 결과가 나오게 만들어 보겠습니다.
