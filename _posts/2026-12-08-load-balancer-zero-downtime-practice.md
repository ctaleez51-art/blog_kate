---
title: "로드밸런서로 무중단 배포 구성하기 실습 기록"
date: 2026-12-08 17:14:34 +0900
categories: [Docker]
tags: [Docker, Nginx, 로드밸런서, 무중단 배포, 블루그린, 롤링 배포, Supabase, 학습기록]
---

> 모두의연구소 AI 에이전트 과정 학습 기록입니다.
> Claude와의 대화 내용을 Claude가 초안으로 정리하고, 제가 검토·수정했습니다.
{: .prompt-info }

8노드 「로드밸런서로 무중단 배포 구성하기」를 실습 기록, 시각화, 모션 순서로 정리했습니다.

## 실습 기록

8노드 실습은 2026-12-08에 했고, 명령을 실행한 시간은 14:28~17:01입니다.

- 실습 앱: 앞 노드에서 만든 `friend-agent` (하루친구 앱)
- 실행 환경: 내 PC의 Docker. 컨테이너 셋을 `bg-lab` 이라는 네트워크로 묶었다
  - `blue`, `green`: 같은 앱을 띄운 컨테이너 둘. 화면 위 띠에 BLUE / GREEN 이 보이게 했다
  - `bg-nginx`: 앞에서 요청을 받아 blue나 green으로 보내는 Nginx. 바깥에는 이것만 8080번으로 열었다
- 요청 세기: 0.2초마다 `/version` 을 물어보고, 어느 컨테이너가 답했는지와 실패를 세는 스크립트를 켜 두고 바꿨다

### 한 줄로

Nginx 메모(`default.conf`) 한 줄만 고치고 reload하면, 요청이 하나도 끊기지 않고 blue에서 green으로 넘어간다. 다만 컨테이너 안에 저장한 약속은 넘어가지 않아서, 저장소를 컨테이너 밖(Supabase)으로 옮기고 나서야 어느 쪽으로 바꿔도 약속이 남았다.

### 화면으로 보기

**1. blue에서 green으로.** 주소는 그대로 `localhost:8080` 인데, Nginx 메모를 바꾸고 reload하니 위 띠가 BLUE에서 GREEN으로 바뀌었다.

![localhost:8080 에서 BLUE 띠가 보이는 화면](/assets/files/lb-practice-01-blue.png)

![같은 주소에서 GREEN 띠가 보이는 화면](/assets/files/lb-practice-02-green.png)

**2. 약속이 컨테이너 안에 있을 때.** blue에서 "내일 아침 8시에 물 마시라고 알려 줘"로 약속을 만들었다. green으로 바꾸니 약속이 안 보였고, blue로 되돌리니 다시 보였다. blue를 `docker restart` 하니 약속이 사라졌다. 왼쪽 아래 "저장소: 서버 메모리 (재배포하면 사라짐)"가 그 이유다.

![blue에 약속이 저장된 화면](/assets/files/lb-practice-03-memory-reminder-blue.png)

![green으로 바꾸니 약속이 없다고 나오는 화면](/assets/files/lb-practice-04-memory-green-empty.png)

![blue를 다시 켜니 약속이 사라진 화면](/assets/files/lb-practice-05-memory-restart-lost.png)

**3. 약속을 Supabase에 둘 때.** blue에서 만든 약속이 green에서도 보였다. 왼쪽 아래가 "게스트로 사용 중"으로 바뀌었다.

![green에서도 blue에서 만든 약속이 보이는 화면](/assets/files/lb-practice-06-supabase-green-reminder.png)

**4. 오타 하나에 502.** 메모에 `blue` 를 `bleu` 로 잘못 적고 reload하니 이 화면이 나왔다. `nginx -t` 는 통과했다. `nginx -t` 는 문법만 보고, 그 이름의 컨테이너가 있는지는 보지 않는다.

![502 Bad Gateway 화면](/assets/files/lb-practice-07-502-typo.png)

**5. 시크릿 창은 다른 손님.** 시크릿 창에서는 약속이 없었다. 시크릿 창은 새 게스트로 들어가서, 다른 사람의 약속은 보이지 않는다.

![시크릿 창에서 약속이 없는 화면](/assets/files/lb-practice-08-incognito-other-guest.png)

**6. 가게를 통째로 헐고 다시 지어도 (과제 1).** `docker compose down` 으로 컨테이너 셋과 네트워크를 지우고 `docker compose up -d` 로 다시 띄웠다. 원래 창에서 약속이 그대로 보였다. 약속은 컨테이너가 아니라 Supabase에 있기 때문이다.

![compose로 다시 띄운 뒤에도 약속이 보이는 화면](/assets/files/lb-practice-09-compose-rebuilt-reminder.png)

### 측정 결과

| 측정 | 한 일 | 요청 | 실패 |
| --- | --- | --- | --- |
| ① | blue → green 바꾸기 | 536건 | 0건 |
| ② | green → blue 되돌리기 | 393건 | 0건 |
| ③ | blue 3 : green 1로 나눠 보내기 | 145건 (blue 109, green 36) | 0건 |
| ④ | 손님 받던 green 끄기 (기본 설정) | 161건 | **14건** |
| ⑤ | `proxy_connect_timeout 1s` 넣고 다시 green 끄기 | 270건 | 0건 |
| ⑥ | 과제 1: compose로 띄운 뒤 blue → green | 581건 | 0건 |
| ⑦ | 과제 2: 롤링 배포 app1 | 1,454건 | 0건 |
| ⑧ | 과제 2: 롤링 배포 app2·app3 | 1,455건 | 0건 |
| ⑨ | 과제 3: 경비원 스크립트 켜 두고 green 끄기 | 271건 | **2건** |

### 스텝별 기록

| 스텝 | 한 일 | 결과 |
| --- | --- | --- |
| 1~3 | 교안 읽기, 퀴즈 | 고가용성, 단일 장애점, 배포 방식(롤링·블루그린·카나리), Nginx 설정 |
| 4 | 네트워크 `bg-lab`, 컨테이너 blue·green, Nginx 띄우기 | `localhost:8080` 에 BLUE. `/version` 이 `blue` |
| 4 | Nginx 안에서 green에 직접 물어보기 | green도 정상. 손님은 아직 blue로만 감 |
| 5 | 메모 blue → green, reload | 536건 중 실패 0 |
| 5 | 메모 green → blue (되돌리기) | 393건 중 실패 0 |
| 5 | `weight=3` 으로 나눠 보내기 | blue 109건, green 36건, 실패 0 |
| 5 | green 끄기 (기본 설정) | 실패 14건. 하나에 2초씩 기다리다 끊김. Nginx 로그에 green을 빼는 줄은 약 38초 뒤에 찍힘 |
| 5 | `proxy_connect_timeout 1s` 넣고 다시 끄기 | 실패 0. 대신 약 12초마다 1초 걸린 요청이 하나씩 있음(green을 다시 두드려 보는 것) |
| 5 | 약속 만들고 green으로 바꾸기, 되돌리기, blue 다시 켜기 | 안 보임 → 다시 보임 → 사라짐 |
| 6 | Supabase 새 프로젝트, 테이블 만들기, 익명 로그인 켜기, `.env` 에 연결 | 약속이 blue·green 어디서나 보이고, blue를 다시 켜도 남음 |
| 6 | 메모에 `bleu` 오타 | 502. 고치고 reload하니 정상 |
| 7 | 정리와 회고 | 실행 없음 |
| 과제 1 | `compose.yaml` 한 장으로 `docker compose up -d` | 컨테이너 셋과 네트워크가 한 번에 뜸 |
| 과제 1 | `down` → `up -d`, 그 뒤 blue → green | 약속 그대로, 581건 중 실패 0 |
| 과제 2 | v1 컨테이너 셋(app1~3)을 메모에 넣고 하나씩 v2로 | v1·v2가 섞여 답하다가 v2만 남음, 실패 0 |
| 과제 3 | 경비원 스크립트(`health_guard.py`) 켜 두고 green 끄기 | green이 꺼지고 5.4초 만에 메모에서 빠짐. 실패 14건 → 2건 |

### 메모(default.conf)에 적은 것

나눠 보내기와 1초만 기다리기:

```nginx
upstream active_app {
    zone active_app 64k;
    server blue:8080 weight=3;
    server green:8080;
}
server {
    listen 80;
    location / {
        proxy_pass http://active_app;
        proxy_connect_timeout 1s;
    }
}
```

롤링 배포에서 app1을 바꿀 때 (휴업 팻말):

```nginx
    server app1:8080 down;
    server app2:8080;
    server app3:8080;
```

순서는 **메모에 `down` 적고 저장 → reload → app1을 v2로 새로 띄우기 → `down` 지우고 저장 → reload** 다.

### 하다가 걸린 것

- **`nginx -t` 를 통과했는데 502.** 메모에 `bleu` 라고 잘못 쳤다. `nginx -t` 는 문장 모양만 보기 때문에 통과했다. 게다가 `bleu` 라는 이름을 인터넷 쪽 DNS가 어딘가의 진짜 주소로 찾아 줘서, Nginx 로그에는 "이름을 못 찾음"이 아니라 "연결 거부"가 찍혔다. 이름이 틀려도 오류 모양이 다르게 나올 수 있다.
- **저장하기 전에 reload.** 롤링 배포에서 app1을 바꿀 때 Nginx 로그에 app1 연결 거부가 1건 찍혔다. 메모를 저장하기 전에 reload해서 `down` 이 아직 안 들어갔던 것으로 보인다. 그 요청은 Nginx가 다른 컨테이너로 다시 보내서 내 쪽 실패는 아니었다. app2·app3은 "저장 → reload" 순서를 지켰더니 한 건도 없었다.
- **메모를 고치다 `}` 를 지움.** 과제 3에서 server 줄을 바꾸다가 upstream을 닫는 `}` 까지 지웠다. reload하기 전에 다시 열어 보고 넣었다.
- **측정 시간에 쫓김.** 요청 세기를 300초로 켜 놓고 app1·app2·app3을 그 안에 다 바꾸려다 순서가 꼬였다. 측정은 바꾸기 바로 앞에 켜고, 시간이 모자라면 다시 켜면 된다.
- **앱 터미널의 Run 버튼.** 비어 있는 터미널이 있으면 거기서 실행하고, 다른 일을 하는 중이면 새 탭을 열었다. 그래서 경비원 스크립트를 두 번 켜는 일이 생겼다.
- **Supabase 무료 플랜은 켜 둔 프로젝트가 2개까지.** 안 쓰는 프로젝트 둘을 일시정지하고 새로 만들었다. 만들 때 교안에 없는 Data access 선택지 세 개가 나왔고, 셋 다 켰다(앱이 Data API로 테이블을 읽고, SQL 파일에 권한 주는 줄이 없어서).
- **시크릿 창에서 약속이 안 보임.** 원래 창과 시크릿 창은 서로 다른 게스트다. 약속은 만든 게스트에게만 보인다.

### 끝난 상태

- 내 PC: Compose로 띄운 blue·bg-nginx, 롤링 배포용 app1~3(v2)이 아직 떠 있고, green은 멈춰 있다
- 메모는 blue만 살아 있고 green 줄은 경비원이 `#` 으로 막아 둔 상태
- Supabase에 실습용 프로젝트가 하나 있다

### 나중에 할 것

- 실습용 컨테이너와 네트워크 정리
- 경비원(능동 헬스 체크)과 1초 대기(`proxy_connect_timeout`)를 함께 써서 남은 2건도 막히는지 보기

## 시각화

실습하면서 남긴 요청 기록 5,266건과 그 사이에 한 일(reload, 컨테이너 끄기 등)을 그대로 다시 트는 페이지입니다. 위 측정 ①~⑨를 하나씩 골라 재생하면, 요청 하나가 점 하나로 Nginx를 지나 blue·green(또는 v1·v2)으로 가고, 실패는 빨갛게 쌓입니다. 아래 막대그래프는 1초마다 몇 건이 어디서 답했는지입니다.

- [실습 기록 재생 페이지 열기]({{ site.baseurl }}/assets/files/lb-practice-replay.html)

## 모션

실습 내용을 식당에 빗대어 움직이는 그림으로 풀었습니다. 실제 기록이 아니라 원리를 보여 주는 그림입니다. 손님은 요청, 안내원은 Nginx, 주방은 컨테이너, 장부는 Supabase입니다.

- [식당으로 보는 모션 열기]({{ site.baseurl }}/assets/files/lb-practice-motion.html)

| 장면 | 보여 주는 것 |
| --- | --- |
| 0 | 등장인물: 손님·안내원·주방·메모 |
| 1 | 메모 한 줄로 주방 바꾸기 |
| 2 | 3 : 1로 나눠 보내기 |
| 3 | 주방이 쓰러지면 손님이 기다리다 돌아감, 1초만 기다리기로 바꾸면 다른 주방으로 |
| 4 | 장부가 주방 안에 있으면 사라지고, 밖(Supabase)에 있으면 남음 |
| 5 | 레시피(compose.yaml) 한 장으로 가게 다시 짓기 |
| 6 | 휴업 팻말 걸고 주방 하나씩 바꾸기 (롤링 배포) |
| 7 | 경비원이 2초마다 문을 두드리다 쓰러진 주방을 메모에서 지움 |
