# 26_02_webPractice03 · Docker 이미지와 컨테이너 실습

웹서비스설계 (2) 한국어 분반 13주차 실습 3입니다.
작은 HTML 페이지를 Nginx 기반 Docker 이미지로 만들어 실행하고, 다음 내용을 직접 확인합니다.

- 이미지와 컨테이너의 차이
- 호스트 포트와 컨테이너 포트의 연결
- 같은 이미지로 만든 컨테이너 사이의 파일 격리
- 재시작과 재생성(삭제 후 다시 만들기)의 차이
- v1에서 v2로의 변경이 반영되는 과정

## 파일 구성

| 파일 | 역할 |
|---|---|
| `Dockerfile` | `nginx:1.28-alpine`을 기본 이미지로 하고, `index.html`을 Nginx 웹 루트에 복사합니다. |
| `.dockerignore` | 빌드 컨텍스트에 `Dockerfile`과 `index.html`만 포함합니다. |
| `index.html` | 컨테이너 안의 Nginx가 제공하는 웹페이지입니다. 제목의 버전 문구로 v1/v2를 구분합니다. |

## 실행 환경

- Docker Desktop 또는 Docker Engine (Linux 컨테이너)
- 첫 빌드 시 `nginx:1.28-alpine` 다운로드를 위해 인터넷 연결이 필요합니다.

## 실행 방법

이 폴더(`Dockerfile`이 있는 위치)에서 터미널을 열고 실행합니다.

```bash
# 1. 이미지 빌드
docker build -t wsd13ko:v1 .

# 2. 컨테이너 실행 (내 PC 18381번 → 컨테이너 80번)
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1

# 3. 상태 확인
docker ps --filter name=wsd13ko-
```

브라우저에서 <http://127.0.0.1:18381> 에 접속합니다.

### v2 빌드·실행

`index.html` 수정 후 새 이미지를 빌드하고, v1과 다른 포트로 실행해 비교합니다.

```bash
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

<http://127.0.0.1:18381> (v1)과 <http://127.0.0.1:18383> (v2)을 비교합니다.
기존 v1 컨테이너는 v2 이미지를 빌드해도 자동으로 바뀌지 않습니다.

### 사용 포트

| 컨테이너 | 이미지 | 호스트 포트 → 컨테이너 포트 |
|---|---|---|
| `wsd13ko-a` | `wsd13ko:v1` | 18381 → 80 |
| `wsd13ko-b` | `wsd13ko:v1` | 18382 → 80 |
| `wsd13ko-v2` | `wsd13ko:v2` | 18383 → 80 |

### 정리

```bash
docker stop wsd13ko-a wsd13ko-b wsd13ko-v2
docker rm wsd13ko-a wsd13ko-b wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2
```

## 버전 변경 내역

| 버전 | 변경 내용 | 이미지 태그 |
|---|---|---|
| v1 | 시작 코드. 제목 `Release v1 is online.` | `wsd13ko:v1` |
| v2 | `index.html`의 제목을 `Release v2 is online.`으로 변경 (22번 줄) | `wsd13ko:v2` |

각 버전의 변경 내용은 커밋 이력(`v1: ...`, `v2: ...`)에서도 확인할 수 있습니다.
