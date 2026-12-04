---
title: "Dockerfile로 실행환경 정하기 실습 기록"
date: 2026-12-04 17:09:41 +0900
categories: [Docker]
tags: [Docker, Dockerfile, Cloud Run, OCR, staging, 학습기록]
---

> 모두의연구소 AI 에이전트 과정 학습 기록입니다.
> Claude와의 대화 내용을 Claude가 초안으로 정리하고, 제가 검토·수정했습니다.
{: .prompt-info }

6노드 「Dockerfile로 실행환경 정하기」를 용어 설명, 실습 기록, 시각화 순서로 정리했습니다.

## 용어 설명

실습을 시작하기 전에, 이 노드에 나오는 말들을 냉동식품 가게에 빗대어 그림으로 정리했습니다. 밀키트, 냉동식품, 데워서 차린 한 끼 세 가지만 기억하면 나머지가 따라옵니다.

- [그림으로 보는 도커 용어 설명 열기]({{ site.baseurl }}/assets/files/dockerfile-practice-terms.html)

| 용어 | 냉동식품 가게에서는 | 실제로는 |
| --- | --- | --- |
| Dockerfile | 레시피 | 이미지를 만드는 순서를 적은 파일 |
| 빌드 컨텍스트 | 밀키트 | 빌드할 때 도커에 넘기는 폴더. Dockerfile과 내 코드가 들어 있음 |
| 이미지 | 냉동식품 | 실행에 필요한 것을 묶은, 바뀌지 않는 꾸러미 |
| 컨테이너 | 데워서 차린 한 끼 | 이미지를 실행한 것. 여러 개를 띄울 수 있음 |
| buildpacks | 자동 포장기 | 코드만 보고 이미지를 알아서 만드는 도구 |
| 베이스 이미지 | 밥이 깔린 기본 용기 | Dockerfile이 출발점으로 삼는 이미지 |
| 시스템 패키지 | 따로 사 온 양념 | 운영체제에 따로 설치하는 프로그램 (tesseract) |
| 레이어 | 냉동식품의 한 층 | Dockerfile 한 줄이 만든 변경 묶음 |
| 태그 | 이름표 | 같은 이름의 이미지 중 어느 것인지 가리키는 이름 |
| 다이제스트 | 지문 | 이미지 내용으로 계산한 고유한 값 |
| 포트 | 문 번호 | 들어온 연결을 어느 프로그램에 줄지 정하는 번호 |
| 시크릿 | 가게 열쇠 | 밖에 드러나면 안 되는 값. 실행할 때 건넴 |
| 리비전 | 오늘의 메뉴판 | 이미지에 설정을 더한 것 |
| 인스턴스 | 지금 나가 있는 한 끼 | 리비전으로 실행 중인 컨테이너 |

## 실습 기록

6노드 실습은 2026-12-04 10:39~16:49에 했습니다.

- 실습 앱: 앞 노드에서 Cloud Run에 올린 `friend-agent` (하루친구 앱)
- 저장소: <https://github.com/ctaleez51-art/friend-agent>
- 실행 환경: Windows PowerShell. `gcloud` 대신 `gcloud.cmd`, 가상환경은 켜지 않고 `.venv\Scripts\python.exe` 를 직접 불러 씀
- 새로 깐 것: tesseract 5.5.3(한국어 데이터 포함), Docker Desktop(WSL 2), MSYS2와 libheif 1.23.5

### 한 줄로

사진에서 글자를 읽는 기능이 내 PC에서는 되고 staging에서는 안 됐다. 코드가 아니라 서버에 tesseract라는 프로그램이 없어서였다. 서버에 올릴 것을 어떻게 만들지 Dockerfile에 적어 올리니, 내 PC 컨테이너·staging·production 세 곳에서 같은 사진이 같은 글자로 읽혔다.

### 화면으로 보기

**1. staging에서는 안 됨.** 내 PC에서 읽히던 일정표 사진이 staging에서는 이렇게 나왔다. 원인은 이 안내가 아니라 Cloud Run 로그의 오류 줄(`tesseract 프로그램을 찾을 수 없습니다`)에서 찾았다.

![staging에서 사진을 보내면 뜨는 안내: 사진에서 글자를 읽는 프로그램이 서버에 없습니다](/assets/files/dockerfile-practice-01-staging-fail.png)

**2. 컨테이너 안의 포트는 문을 달아 줘야 열린다.** 컨테이너 안에서 8000번으로 켠 웹 서버를 `-p 9000:8000` 으로 이으니 `localhost:9000` 은 열리고, `localhost:8000` 은 안 열렸다.

![localhost:9000 에서 보이는 컨테이너 안 폴더 목록](/assets/files/dockerfile-practice-02-port-9000.png)

![localhost:8000 은 연결 거부](/assets/files/dockerfile-practice-03-port-8000-refused.png)

**3. 내 PC에서 만든 이미지로 켜니 읽힘.** 이번에 글자를 읽은 것은 내 PC에 깐 tesseract가 아니라 이미지 안에 들어간 tesseract다.

![내 PC 컨테이너에서 일정표 사진을 읽은 화면](/assets/files/dockerfile-practice-04-local-container-ocr.png)

**4. 구글이 내 Dockerfile대로 만들었는지 확인.** Cloud Build 로그에 `FROM python:3.13-slim-bookworm` 과 tesseract를 까는 단계가 찍혀 있다.

![Cloud Build 로그의 tesseract-ocr 설치 단계](/assets/files/dockerfile-practice-05-cloud-build-tesseract.png)

**5. staging에서도 읽힘.** 1번과 같은 곳, 같은 사진이다.

![staging에서 일정표 사진을 읽은 화면. 위에 테스트 환경 배너가 보인다](/assets/files/dockerfile-practice-06-staging-ocr.png)

**6. production 배포와 확인.** production은 내가 승인 버튼을 눌러야 올라간다.

![production 배포가 Success로 끝난 GitHub Actions 화면](/assets/files/dockerfile-practice-07-production-deploy.png)

![production에서 일정표 사진을 읽은 화면](/assets/files/dockerfile-practice-08-production-ocr.png)

**7. 영수증 사진은 세 곳에서 같은 글자로 읽힘.** 차례로 내 PC 컨테이너, staging, production이다. 읽힌 글자는 세 곳이 똑같고, 금액·날짜는 맞지만 가게 이름·항목 이름은 깨진다. 아래 하루의 대답은 세 곳이 다 다르다.

![내 PC 컨테이너에서 영수증 사진을 읽은 화면](/assets/files/dockerfile-practice-09-local-container-receipt.png)

![staging에서 영수증 사진을 읽은 화면](/assets/files/dockerfile-practice-10-staging-receipt.png)

![production에서 영수증 사진을 읽은 화면](/assets/files/dockerfile-practice-11-production-receipt.png)

**8. 아이폰 사진(HEIC)도 읽힘 (과제 3).** 같은 영수증을 HEIC로 바꿔 보냈다. 차례로 내 PC, 내 PC 컨테이너, staging, production이다. 내 PC만 글자가 조금 다르고, 나머지 세 곳은 같다.

![내 PC에서 HEIC 사진을 읽은 화면](/assets/files/dockerfile-practice-12-pc-heic.png)

![내 PC 컨테이너에서 HEIC 사진을 읽은 화면](/assets/files/dockerfile-practice-13-local-container-heic.png)

![staging에서 HEIC 사진을 읽은 화면. 엉뚱한 약속이 저장됐다](/assets/files/dockerfile-practice-14-staging-heic.png)

![production에서 HEIC 사진을 읽은 화면](/assets/files/dockerfile-practice-15-production-heic.png)

### 스텝별 기록

| 스텝 | 한 일 | 결과 |
| --- | --- | --- |
| 1 | 교안 읽기 | - |
| 2 | 내 PC에 tesseract 설치, `.env` 에 `OCR_ENABLED=true` 넣고 일정표 사진 보내기 | 한국어 일정 세 줄을 정확히 읽음 |
| 2 | 영수증 사진도 보내 봄 | 금액·날짜는 맞고 가게 이름·항목 이름은 깨짐 |
| 2 | staging에 `OCR_ENABLED=true` 넣고 같은 사진 보내기 | 실패: "사진에서 글자를 읽는 프로그램이 서버에 없습니다" |
| 2 | Cloud Run 로그에서 원인 찾기 | `POST /api/ocr` 500, ERROR `tesseract 프로그램을 찾을 수 없습니다` |
| 3 | Docker Desktop 설치, 공식 Python 이미지 실행 | `Python 3.13.18`. 이 이미지에도 tesseract는 없음 |
| 3 | 컨테이너 `note-a` 에서 파일을 만들고, 새 컨테이너에서 같은 파일 읽기 | 첫째 `메모`, 둘째 `파일 없음`. 컨테이너끼리 파일을 못 봄 |
| 3 | `web-a`(9000→8000), `web-b`(9001→8000) 켜고 `web-c` 를 9000번으로 하나 더 | 9000·9001은 열림, 8000은 안 열림, `web-c` 는 `port is already allocated` |
| 4 | 브랜치 `add-dockerfile`, 예시 Dockerfile·`.dockerignore` 복사, 다섯 가지 확인 | 파이썬 버전 고정, tesseract 설치 줄, `USER appuser`, `PORT`, `.env` 제외 모두 있음 |
| 5 | `docker build -t friend-agent:local .` | 7단계, 40.5초 |
| 5 | 만든 이미지로 켜고 사진 보내기 | 일정표·영수증 모두 읽힘 |
| 5 | 이미지 안 들여다보기 | `.env` 없음, `__pycache__` 없음, 실행 사용자 `appuser`, 크기 473MB(압축 109MB) |
| 5 | 다시 빌드 두 번 | 안 바꾸면 0.8초(전부 `CACHED`), README만 바꾸면 1.6초(`COPY . .` 부터만 새로) |
| 6 | `deploy.yml` 의 `flags:` 끝에 `--clear-base-image`, 세 파일 커밋, PR #18 → staging | 검사 2개 통과, 머지, staging 배포 |
| 6 | Cloud Build 기록 확인 | 1분 14초 성공. 로그에 `FROM` 줄과 tesseract 설치 단계 |
| 6 | staging에서 사진 보내기 | 읽힘. 글자가 내 PC 컨테이너 때와 같음 |
| 6 | staging→main PR #19, production 배포 승인, production에 `OCR_ENABLED=true` | 배포 Success, production에서도 같은 글자로 읽힘 |
| 7 과제 1 | 컨테이너에서 대화한 뒤 지우고 같은 이미지로 다시 켜기 | 대화가 남아 있지 않음. 컨테이너는 켤 때마다 새로 시작 |
| 7 과제 2 | 같은 Dockerfile로 캐시 없이 두 번 빌드 | 이미지 ID는 서로 다르고, 깔린 라이브러리 목록은 같음 |
| 7 과제 3 | 아이폰 사진(HEIC) 받기 붙이기: 내 PC에 libheif 설치 → 기능 구현 → Dockerfile에 `libheif-examples` 추가 → PR #20 → staging | 내 PC, 내 PC 컨테이너, staging에서 HEIC 사진이 읽힘 |
| 7 과제 3 추가 | 교안에는 없지만 production까지 올림(PR #21) | production에서도 읽힘 |
| 8 | 정리와 회고 | 실행 없음 |

### 하다가 걸린 것

- **8080번이 이미 쓰이는 중.** 과제 1에서 컨테이너를 켜려니 `port is already allocated` 가 났다. 5스텝에서 켠 컨테이너가 꺼진 줄 알았는데 56분째 켜져 있었다. `docker ps -a` 로 찾아 `docker stop` 으로 껐다. 창에서 안 보여도 컨테이너는 뒤에서 돌 수 있다.
- **`no pull requests found`.** 과제 3에서 `git commit` 과 `gh pr create` 를 건너뛰고 푸시부터 했다. 올라간 것이 비어 있었고(`Total 0`), PR도 없었다. 빠진 두 명령을 하고 다시 올렸다.
- **내 PC에서만 실패하는 테스트.** `.env` 에 `OCR_ENABLED=true` 를 넣어 둔 탓에 "사진 기능은 기본으로 꺼져 있다"를 보는 테스트 하나가 내 PC에서 실패했다. 스위치를 끄고 돌리면 11개 다 통과하고, CI에서도 통과한다.
- **같은 사진, 같은 글자인데 하루의 대답은 매번 다름.** 영수증 글자가 세 곳에서 똑같이 읽혔는데, 하루는 한 번은 "저장할 게 없다", 한 번은 엉뚱한 약속을 만들어 저장, 한 번은 "뭘 해야 하는지 알려 달라"고 했다. 사진 읽기는 같아졌지만 그 뒤의 대답은 매번 달라진다.
- **HEIC는 내 PC와 컨테이너에서 글자가 조금 다르게 읽혔다.** 내 PC의 libheif(1.23.5)와 이미지 안의 libheif 버전이 달라서인 것으로 보인다. 컨테이너·staging·production 세 곳끼리는 같았다.

### Dockerfile에 더한 줄 (과제 3)

```dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends tesseract-ocr tesseract-ocr-kor libheif-examples \
    && rm -rf /var/lib/apt/lists/*
```

`libheif-examples` 는 아이폰 사진(HEIC)을 일반 사진(JPEG)으로 바꾸는 프로그램이 든 꾸러미다. 이 줄이 없었다면 내 PC에서는 되고(직접 깔았으니까), 내 PC 컨테이너에서 처음 문제가 드러났을 것이다. 그래서 staging에 올리기 전에 내 PC 컨테이너에서 먼저 확인한다.

### 끝난 상태

- production과 staging 모두 Dockerfile로 만든 이미지로 돌고 있고, 사진 읽기와 HEIC 받기가 켜져 있음
- 내 PC는 `add-heic` 브랜치. 이미지 `friend-agent:local` 과 `python:3.13-slim-bookworm` 이 남아 있음

### 나중에 할 것

- staging과 production은 같은 Dockerfile로 따로 만든 이미지라 완전히 같은 물건이 아니다(과제 2에서 확인). 확인한 이미지를 그대로 내보내는 방법은 다음 노드에서 한다.
- 세무신고앱: 폰으로 찍은 사진은 누워 있는 경우가 있어 세워서 읽게 해야 한다. 영수증은 tesseract 기본 설정만으로는 가게 이름·항목 이름을 믿을 수 없었다.

## 시각화

실습하면서 남긴 기록 66개를 순서대로 다시 볼 수 있게 만든 재생 페이지입니다. 재생을 누르면 한 일이 위에 하나씩 쌓이고, 어느 곳에서 사진 읽기가 되고 안 됐는지가 단계마다 바뀌는 것을 볼 수 있습니다.

- [실습 재생 페이지 열기]({{ site.baseurl }}/assets/files/dockerfile-practice-replay.html)
