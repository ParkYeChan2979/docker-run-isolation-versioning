# docker-run-isolation-versioning

웹서비스설계 (2) 한국어 분반 · 13주차 실습 3
**Docker 이미지와 컨테이너 실행·격리·버전 변경 실습**

최소 HTML 페이지(`index.html`)를 Nginx 기반 이미지에 담아 실행하고, 이미지와 컨테이너의 차이·포트 연결·파일 격리·재시작과 재생성·v1 → v2 버전 변경을 확인한 실습 저장소입니다.

## 파일 구성

| 파일 | 역할 |
|---|---|
| `Dockerfile` | `FROM nginx:1.28-alpine`으로 기본 이미지를 지정하고, `COPY`로 빌드 시점의 `index.html`을 이미지 안의 `/usr/share/nginx/html/index.html`에 넣습니다. |
| `.dockerignore` | 빌드 컨텍스트에 `Dockerfile`과 `index.html`만 포함합니다. |
| `index.html` | 컨테이너의 Nginx가 제공하는 웹페이지. 제목 문구로 버전을 구분합니다. |

## 실행 환경

- Docker Desktop 또는 Docker Engine (Linux 컨테이너)
- 이 저장소 폴더(`Dockerfile`과 `index.html`이 있는 위치)에서 터미널을 엽니다.

## 이름과 포트

| 구분 | 이름 / 태그 | 호스트 포트 → 컨테이너 포트 |
|---|---|---|
| 이미지 | `wsd13ko:v1`, `wsd13ko:v2` | — |
| 컨테이너 A | `wsd13ko-a` (v1) | `127.0.0.1:18381` → `80` |
| 컨테이너 B | `wsd13ko-b` (v1) | `127.0.0.1:18382` → `80` |
| v2 컨테이너 | `wsd13ko-v2` (v2) | `127.0.0.1:18383` → `80` |

## 실행 방법

> 저장소의 최종 `index.html`은 **v2**(`Release v2 is online.`) 상태입니다.
> v1부터 순서대로 재현하려면 아래 2단계처럼 v1 커밋(`b31759d`)의 `index.html`을 꺼낸 뒤 빌드하고, 4단계에서 v2로 되돌립니다.

```bash
# 0. 저장소 받기
git clone https://github.com/ParkYeChan2979/docker-run-isolation-versioning.git
cd docker-run-isolation-versioning

# 1. 환경 확인
docker version

# 2. v1 이미지 빌드 및 컨테이너 A 실행
git checkout b31759d -- index.html      # index.html을 v1 문구로 되돌림
docker pull nginx:1.28-alpine
docker build -t wsd13ko:v1 .
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
# 브라우저: http://127.0.0.1:18381  →  "Release v1 is online."

# 3. 같은 v1 이미지로 컨테이너 B 실행
docker run -d --name wsd13ko-b -p 127.0.0.1:18382:80 wsd13ko:v1
# 브라우저: http://127.0.0.1:18382

# 4. index.html을 v2로 수정한 뒤 v2 이미지 빌드 및 실행
git checkout main -- index.html         # index.html을 v2 문구로 복원 (= 실습 6의 파일 수정)
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
# 브라우저: http://127.0.0.1:18383  →  "Release v2 is online."

# 5. 실습 자원 정리 (이 실습의 컨테이너 3개와 이미지 태그 2개만)
docker stop wsd13ko-a wsd13ko-b wsd13ko-v2
docker rm wsd13ko-a wsd13ko-b wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2
docker ps -a --filter name=wsd13ko-
docker image ls wsd13ko
```

## 버전 변경 기록

| 버전 | 이미지 태그 | 변경 내용 |
|---|---|---|
| v1 | `wsd13ko:v1` | 제공된 시작 코드. `<h1>Release v1 is online.</h1>` |
| v2 | `wsd13ko:v2` | `index.html` 22행의 제목 문구만 수정. `<h1>Release v2 is online.</h1>` |

```diff
-  <h1>Release v1 is online.</h1>
+  <h1>Release v2 is online.</h1>
```

커밋 이력에서도 확인할 수 있습니다: `v1: 제공된 시작 코드 …` → `v2: 제목 문구를 Release v2로 변경`.

### v2가 반영되기까지의 단계

1. **로컬 파일 수정** — 내 컴퓨터의 `index.html`만 바뀝니다. 이미 실행 중인 v1 컨테이너는 그대로 v1을 보여줍니다.
2. **이미지 빌드** (`docker build -t wsd13ko:v2 .`) — `COPY`가 빌드 시점의 수정된 `index.html`을 새 이미지 `wsd13ko:v2`에 넣습니다. `wsd13ko:v1` 이미지는 그대로 남습니다.
3. **컨테이너 실행** (`docker run … wsd13ko:v2`) — v2 이미지로 새 컨테이너를 만들어야 v2 페이지가 서비스됩니다. 기존 v1 컨테이너는 자동으로 교체되지 않습니다.
