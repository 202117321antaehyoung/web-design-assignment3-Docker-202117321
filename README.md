# 웹서비스설계 13주차 실습 3 — Docker 이미지와 컨테이너

최소 HTML 페이지를 Nginx 기반 Docker 이미지로 만들어 실행하고, 이미지와 컨테이너의 차이·포트 연결·파일 격리·재시작과 재생성·v1→v2 변경을 확인한 실습입니다.

- 학번 / 이름: 202117321 / 안태형
- 실습 환경: Windows 11 (x64), Docker Desktop 4.101.0 (Engine 29.10.1, WSL 2 기반 Linux 컨테이너), IntelliJ 내장 터미널(PowerShell)

## 파일 구성

| 파일 | 설명 |
|---|---|
| `Dockerfile` | `nginx:1.28-alpine`을 기본 이미지로 사용하고 `index.html`을 Nginx 웹 루트에 복사 |
| `.dockerignore` | 빌드 컨텍스트에 `Dockerfile`과 `index.html`만 포함 (`.idea` 등 제외) |
| `index.html` | 실습용 웹페이지 (현재 v2: `Release v2 is online.`) |
| `.gitignore` | IntelliJ 설정 파일(`.idea/`, `*.iml`) 제외 |

```dockerfile
FROM nginx:1.28-alpine
COPY index.html /usr/share/nginx/html/index.html
```

## 실행 방법

### 저장소 받기

```bash
git clone https://github.com/202117321antaehyoung/web-design-assignment3-Docker-202117321.git
cd web-design-assignment3-Docker-202117321
```

Docker Desktop(또는 Docker Engine)을 실행한 뒤 이 폴더에서 터미널을 엽니다.

```bash
docker version          # Client와 Server가 모두 보이는지 확인
docker pull nginx:1.28-alpine
```

### 이미지 빌드 및 컨테이너 실행

```bash
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

브라우저에서 http://127.0.0.1:18383 에 접속하면 `Release v2 is online.`이 표시됩니다.

- `-p 127.0.0.1:18383:80` : 내 PC(127.0.0.1)의 18383번 포트를 컨테이너 내부 Nginx의 80번 포트에 연결
- v1을 실행하려면 `git checkout d4047ea -- index.html`로 v1 파일을 꺼낸 뒤 `wsd13ko:v1` 태그로 빌드하고 18381 포트로 실행합니다. 확인 후 `git checkout main -- index.html`로 되돌립니다.

### 실습에서 사용한 이름과 포트

| 구분 | 이름 | 호스트 포트 → 컨테이너 포트 |
|---|---|---|
| 컨테이너 A | `wsd13ko-a` (이미지 `wsd13ko:v1`) | 18381 → 80 |
| 컨테이너 B | `wsd13ko-b` (이미지 `wsd13ko:v1`) | 18382 → 80 |
| v2 컨테이너 | `wsd13ko-v2` (이미지 `wsd13ko:v2`) | 18383 → 80 |

### 정리

```bash
docker stop wsd13ko-v2
docker rm wsd13ko-v2
docker image rm wsd13ko:v2
```

## v1 → v2 변경 내용

| 커밋 | 내용 |
|---|---|
| `d4047ea` | v1: 제공된 시작 코드 (`<h1>Release v1 is online.</h1>`) |
| `3c4e616` | v2: `index.html`의 제목 문구를 `Release v2 is online.`으로 수정 |

```diff
- <h1>Release v1 is online.</h1>
+ <h1>Release v2 is online.</h1>
```

로컬 `index.html`만 수정해서는 실행 중인 v1 컨테이너가 바뀌지 않습니다. `COPY`는 빌드 시점의 파일을 이미지에 복사하므로, 수정 → `wsd13ko:v2` 빌드 → 새 컨테이너 실행 순서를 거쳐야 v2가 제공됩니다. 실습에서는 18381(v1)과 18383(v2)을 동시에 실행해 비교했습니다.
