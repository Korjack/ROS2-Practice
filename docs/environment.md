# 개발 환경 — Steam Deck + distrobox + ROS 2 Jazzy

> 확인일: 2026-12-12. 명령은 맨 아래 공식 문서를 기준으로 옮겼다. 설치 직전에 원문을 다시 확인한다.

## 기준 조합

| 항목 | 버전 | 비고 |
|---|---|---|
| 호스트 | Steam Deck, SteamOS (데스크톱 모드) | 시스템 영역은 읽기 전용이고 OS 업데이트 때 초기화됨 → 개발 도구는 컨테이너 안에 둔다 |
| 컨테이너 | distrobox + podman | SteamOS 3.5부터 기본 포함 |
| 게스트 OS | Ubuntu 24.04 (Noble) | Jazzy deb 패키지의 공식 대상 |
| ROS 2 | **Jazzy Jalisco** (LTS, 2029년 5월까지) | 이 저장소의 기준 배포판 |
| 시뮬레이터 | **Gazebo Harmonic** | Jazzy의 공식 권장 짝 |
| Python | 3.12 (Ubuntu 24.04 기본) | LeRobot 최신판도 3.12 이상을 요구 |
| 나중 이전 후보 | Lyrical Luth (Ubuntu 26.04, Gazebo Jetty) | 지금은 쓰지 않음 |

**왜 Lyrical이 아니라 Jazzy인가:** Lyrical이 더 새 LTS지만, 5단계에서 쓸 수 있는 Isaac Sim·Isaac ROS가 아직 Jazzy 기준이다. 한 환경으로 끝까지 가려면 Jazzy가 막힘이 적다. 공식 문서 URL은 `https://docs.ros.org/en/jazzy/...` 형식으로 본다.

## 1. distrobox 확인 (호스트, Konsole)

```bash
which distrobox podman
distrobox --version
podman --version
```

SteamOS에 기본으로 들어 있지만 버전이 조금 뒤처진다고 distrobox 문서에 적혀 있다. 명령이 없거나 문제가 있으면 [공식 Steam Deck 가이드](https://github.com/89luca89/distrobox/blob/main/docs/posts/steamdeck_guide.md)대로 `$HOME`에 설치한다 (OS 업데이트 후에도 남는다).

## 2. Ubuntu 24.04 컨테이너 만들기 (호스트)

```bash
distrobox create --name ros2-jazzy --image docker.io/library/ubuntu:24.04
distrobox enter ros2-jazzy
```

알아둘 점:

- 컨테이너는 호스트의 HOME을 **공유**한다. 이 저장소를 HOME 아래에 clone 하면 호스트와 컨테이너가 같은 파일을 본다.
- 그래서 `~/.bashrc`도 공유된다. ROS 설정은 4번처럼 조건부로 넣는다.
- USB 장치도 컨테이너에서 보인다 (0단계 시리얼 센서, 4-4단계 실물 팔).
- 컨테이너를 지워도(`distrobox rm ros2-jazzy`) HOME의 파일은 남는다. 설치한 패키지만 사라진다.
- 지금 셸이 어디인지 헷갈리면 `cat /etc/os-release`로 확인한다.

## 3. ROS 2 Jazzy 설치 (컨테이너 안)

공식 문서 "Ubuntu (deb packages)" 순서 그대로다.

```bash
# 3-1. UTF-8 로케일
locale
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

# 3-2. universe 저장소
sudo apt install software-properties-common
sudo add-apt-repository universe

# 3-3. ROS 2 apt 저장소 (ros2-apt-source 패키지 방식)
sudo apt update && sudo apt install curl -y
export ROS_APT_SOURCE_VERSION=$(curl -fsSL -o /dev/null -w '%{url_effective}' https://github.com/ros-infrastructure/ros-apt-source/releases/latest | awk -F/ '{print $NF}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb

# 3-4. apt 소스에 noble-updates, noble-backports가 있는지 확인 (없으면 ros-dev-tools 의존성 충돌)
grep Suites /etc/apt/sources.list.d/ubuntu.sources
# → "Suites: noble noble-updates noble-backports" 가 아니면 그렇게 고친 뒤:
# sudo apt clean && sudo apt update && sudo apt full-upgrade -y

# 3-5. 개발 도구와 ROS 2 데스크톱 (rviz2, 데모, 튜토리얼 포함)
sudo apt update && sudo apt install ros-dev-tools
sudo apt upgrade
sudo apt install ros-jazzy-desktop
```

## 4. 셸 설정

HOME이 공유되므로, 호스트에서는 건너뛰도록 조건을 건다. `~/.bashrc` 끝에 추가:

```bash
# ROS 2 Jazzy (distrobox 컨테이너 안에서만 존재)
if [ -f /opt/ros/jazzy/setup.bash ]; then
  source /opt/ros/jazzy/setup.bash
fi
```

워크스페이스(`ws/`)를 빌드한 뒤에는 터미널마다 `source ws/install/setup.bash`를 추가로 실행한다.

## 5. 동작 확인

```bash
# 터미널 1
ros2 run demo_nodes_cpp talker
# 터미널 2 (새 터미널에서 distrobox enter ros2-jazzy)
ros2 run demo_nodes_py listener
# 배포판·환경 점검
ros2 doctor --report
```

talker가 `Publishing`, listener가 `I heard`를 출력하면 C++·Python 양쪽이 정상이다.

## 6. 단계별 추가 패키지

필요한 단계에 도달했을 때 설치한다.

| 단계 | 무엇 | 명령 |
|---|---|---|
| 1 | turtlesim | `ros-jazzy-desktop`에 포함 |
| 2 | URDF 도구 | `sudo apt install ros-jazzy-xacro ros-jazzy-joint-state-publisher-gui` |
| 2 | Gazebo Harmonic + ROS 연동 | `sudo apt install ros-jazzy-ros-gz` |
| 2 | ros2_control | `sudo apt install ros-jazzy-ros2-control ros-jazzy-ros2-controllers ros-jazzy-gz-ros2-control` |
| 3 | Nav2 | `sudo apt install ros-jazzy-navigation2 ros-jazzy-nav2-bringup` |
| 3 | SLAM | `sudo apt install ros-jazzy-slam-toolbox` |
| 4-1~ | MuJoCo, PyTorch 등 | 아래 "Python 패키지" 참고 |

## 7. Python 패키지

Ubuntu 24.04는 시스템 Python에 `pip install`을 바로 하지 못하게 막는다 (PEP 668). 학습 코드는 가상환경을 쓴다.

```bash
python3 -m venv ~/venvs/physai
source ~/venvs/physai/bin/activate
pip install mujoco "gymnasium[mujoco]" stable-baselines3 torch
```

- `py/` 아래 코드(ROS와 무관)는 이 가상환경으로 돌린다. Mac에서도 같은 방식.
- ROS 노드가 torch를 import 해야 하는 시점(4-3단계)에 방법을 정하고 여기에 적는다. 후보: `python3 -m venv --system-site-packages`로 만든 가상환경에서 `rclpy`와 torch를 함께 쓰기.

## 8. 화면과 GPU

- Steam Deck은 AMD APU이고 NVIDIA GPU가 없다. Gazebo와 rviz2는 컨테이너 안에서 Mesa(AMD) 드라이버로 그린다. 확인: `sudo apt install mesa-utils && glxinfo -B`.
- 창이 안 뜨거나 `cannot open display` 에러가 나면 공식 Steam Deck 가이드의 `~/.distroboxrc` 설정(`xhost`)을 확인한다.
- `distrobox create --nvidia`는 NVIDIA 장비용이라 Steam Deck에서는 쓰지 않는다.
- CUDA가 필요한 작업(Isaac Sim, 큰 모델 미세조정)을 어디서 할지는 **GPU가 필요한 단계(5단계)에 도달했을 때 정한다.**

## 9. 보조 환경

| 환경 | 쓰임 |
|---|---|
| Mac | `py/` 학습 코드(MuJoCo, PyTorch). ROS 2는 설치하지 않음 |
| Ubuntu PC (GPU 없음) | Steam Deck에서 Gazebo가 너무 느릴 때 시뮬레이터만 분리. 6단계 여러 기기 통신 실습 |

## 출처

- ROS 2 Jazzy Ubuntu 설치: <https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html> (원문: [ros2_documentation jazzy 브랜치](https://github.com/ros2/ros2_documentation/tree/jazzy/source/Installation))
- distrobox 호환성 표 (SteamOS 3.5 기본 포함): <https://github.com/89luca89/distrobox/blob/main/docs/compatibility.md>
- distrobox Steam Deck 가이드: <https://github.com/89luca89/distrobox/blob/main/docs/posts/steamdeck_guide.md>
- Gazebo 버전 짝과 `ros-jazzy-ros-gz`: <https://gazebosim.org/docs/all/ros_installation>
- gz_ros2_control (Jazzy ↔ Harmonic): <https://control.ros.org/jazzy/doc/gz_ros2_control/doc/index.html>
- Nav2 시작하기: <https://docs.nav2.org/getting_started/index.html>
