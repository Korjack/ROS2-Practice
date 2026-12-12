# 0단계 — 개발 기반

## 목표

ROS 2를 시작하기 전에 **환경과 손에 익은 도구**를 갖춘다.
Steam Deck 위 distrobox 컨테이너에 Ubuntu 24.04 + ROS 2 Jazzy를 올리고, ROS 2와 AI 코드의 기본 언어인 Python을 C# 경험에 대응시켜 익힌다.

막히는 시간은 대부분 개념이 아니라 빌드 환경·권한·경로에서 나온다. 이 단계에서 그 습관을 먼저 만든다.

## 핵심 개념

- **distrobox**: 호스트(SteamOS)와 HOME·USB·화면을 공유하는 컨테이너. 개발 도구는 컨테이너 안, 파일은 HOME에
- **apt / 권한**: 패키지 설치, `sudo`, 그룹(시리얼 장치는 보통 `dialout`)
- **Python 가상환경**: Ubuntu 24.04는 시스템 Python에 `pip install`을 막는다 → `venv`
- **이미지와 컨테이너**: 6단계 배포에서 다시 쓴다. Steam Deck에서는 Docker 대신 이미 있는 `podman`(같은 CLI)으로 연습

## 세션 과제

환경 명령은 [docs/environment.md](../../docs/environment.md)에 모아 두었다. 코드는 `py/basics/`, `py/serial_logger/` 아래.

- [ ] **S1. 컨테이너 만들기**
  environment.md 1~2번: distrobox 확인 → `ros2-jazzy` 컨테이너 생성 → 진입.
  호스트와 컨테이너에서 각각 `cat /etc/os-release`, `ls ~`를 실행해 무엇이 같고 무엇이 다른지 기록.
- [ ] **S2. ROS 2 Jazzy 설치와 확인**
  environment.md 3~5번. talker/listener가 통신하는지, `ros2 doctor --report`에 `jazzy`가 찍히는지 확인.
  설치 중 막힌 곳은 `logs/`에 기록 (같은 문제는 다시 온다).
- [ ] **S3. Linux 기본기**
  터미널 단축키, `apt search/show`, 파일 권한(`chmod`, `chown`), 그룹(`groups`, `id`), 환경 변수와 `~/.bashrc`, SSH 키로 GitHub 접속.
  "호스트에서 할 일 / 컨테이너에서 할 일"을 한 장 표로 정리.
- [ ] **S4. Python ↔ C# 대응**
  클래스·프로퍼티·인터페이스, 타입 힌트, 예외, `async/await`, 리스트 컴프리헨션을 C# 코드와 나란히 짜 본다.
  `venv`를 만들고 `pip`으로 패키지 하나를 설치해 import.
- [ ] **S5. C++ 읽기 수준**
  포인터·참조, `std::shared_ptr`/`unique_ptr`, 헤더/소스 분리, `CMakeLists.txt`로 hello world 빌드.
  목표는 작성이 아니라 ROS 2 C++ 예제를 **읽을 수 있는** 수준.
- [ ] **S6. 컨테이너 개념 (podman)**
  호스트에서 `podman run`으로 python 이미지를 띄워 스크립트 실행, `Dockerfile` 하나를 `podman build`.
  distrobox 컨테이너와 이 컨테이너가 무엇이 다른지 정리.
- [ ] **S7. 미니 프로젝트 — 시리얼 센서 로거**
  시리얼 센서(온습도 등)를 `pyserial`로 읽어 시각과 함께 CSV로 남기는 스크립트.
  센서가 없으면 `socat -d -d pty,raw,echo=0 pty,raw,echo=0`로 가상 포트 한 쌍을 만들고, 한쪽에 가짜 값을 흘려 보낸다.
  UTerminal에서 C#으로 하던 일을 Python으로 옮기는 셈. 이 스크립트는 1단계에서 ROS 2 노드가 된다.

## 완료 기준

- 컨테이너 안에서 ROS 2 Jazzy talker/listener가 동작한다.
- 가상환경으로 만든 Python 프로그램(S7)이 CSV를 남기고, 같은 스크립트를 podman 컨테이너 안에서도 돌릴 수 있다.

## 자가 점검 질문 (AI 없이 답하기)

1. distrobox 컨테이너와 호스트는 무엇을 공유하고 무엇을 공유하지 않는가? 컨테이너를 지우면 무엇이 사라지나?
2. `~/.bashrc`에 `source /opt/ros/jazzy/setup.bash`를 조건 없이 넣으면 호스트에서 무슨 일이 생기는가?
3. 시스템 Python에 `pip install`이 막히는 이유는? 가상환경은 무엇을 해결하는가?
4. 시리얼 포트를 열 때 `Permission denied`가 나면 원인 후보와 확인 순서는?
5. 이미지와 컨테이너의 차이는? distrobox가 "보통 컨테이너"와 다르게 동작하는 점은?

## 막힐 때

- 환경 명령 모음: [docs/environment.md](../../docs/environment.md)
- distrobox 문서: <https://github.com/89luca89/distrobox/tree/main/docs>
- Python 공식 튜토리얼: <https://docs.python.org/3.12/tutorial/>
- pyserial: <https://pyserial.readthedocs.io>
