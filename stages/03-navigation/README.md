# 3단계 — 자율 주행과 인식 연결

## 목표

이동 로봇이 온실 지도를 스스로 만들고, 지정한 지점을 돌며 사진을 찍고, 인식 결과를 지도 위에 남긴다.
1~2단계에서 익힌 노드·URDF·Gazebo·TF를 실제 로봇 소프트웨어 구조(Nav2)로 묶는 단계.

> 원래 이 저장소 계획에는 없던 단계로, 채널 학습 로드맵의 3단계(Nav2·이동 로봇·인식)를 옮겨 왔다.
> 4단계(로봇팔·피지컬 AI)와 병행해도 된다. 4-1단계는 Mac에서도 할 수 있다.

## 핵심 개념

- **차동 구동 기구학**: 좌우 바퀴 속도 ↔ 로봇의 선속도 v, 각속도 ω
- **오도메트리와 프레임**: `map` → `odom` → `base_link`. 누가 어떤 변환을 발행하는가
- **SLAM**: 지도를 만들면서 동시에 내 위치를 추정 (`slam_toolbox`)
- **Nav2**: 위치 추정(AMCL), 경로 계획(planner), 경로 추종(controller), costmap, 비헤이비어 트리(BT), 웨이포인트
- **lifecycle 노드**: Nav2 노드들은 configure → activate 순서로 켜진다
- **센서 융합 직관**: 바퀴 오도메트리 + IMU를 칼만 필터로 합치는 이유
- **cv_bridge**: `sensor_msgs/Image` ↔ OpenCV 이미지

## 세션 과제

패키지: `ws/src/greenhouse_bot_description`(URDF), `ws/src/greenhouse_bot_bringup`(launch·설정), `ws/src/greenhouse_patrol`(노드)
설치: [docs/environment.md](../../docs/environment.md) 6번의 3단계 줄 (Nav2, slam_toolbox)

- [ ] **S1. Nav2 예제 먼저 보기**
  `ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False`로 TurtleBot3 시뮬 예제 실행.
  rviz2에서 초기 위치와 목표를 찍어 이동시키고, `ros2 node list`와 `ros2 lifecycle` 명령으로 Nav2 노드 구성을 확인.
  Steam Deck에서 실시간 계수(Gazebo의 RTF)가 얼마나 나오는지 기록.
- [ ] **S2. 차동 구동 로봇 만들기**
  2단계 방법으로 바퀴 2개 + 캐스터 + LiDAR + 카메라 + IMU를 가진 로봇을 xacro로 작성.
  `ros2_controllers`의 `diff_drive_controller`로 구동, `teleop_twist_keyboard`로 조종.
  바퀴 반지름·바퀴 간격으로 (v, ω)를 계산하는 식을 직접 유도하고 `/odom` 값과 비교.
- [ ] **S3. 온실 월드**
  이랑(긴 상자)과 화분이 늘어선 SDF 월드를 만들고 로봇을 spawn.
  rviz2에서 LiDAR 스캔, 카메라 영상, TF 트리(`odom` → `base_link` → 센서들)가 맞게 보이는지 확인.
- [ ] **S4. SLAM으로 지도 만들기**
  `slam_toolbox`를 켜고 키보드로 온실을 한 바퀴 돌며 지도 생성 → `map_saver`로 저장.
  이랑 사이가 좁거나 비슷하게 생겨서 지도가 틀어지는 지점이 있으면 기록.
- [ ] **S5. Nav2를 내 로봇에 연결**
  저장한 지도 + AMCL로 위치 추정, 내 로봇의 footprint·속도 제한을 파라미터로 설정.
  rviz2에서 목표를 찍어 이동. costmap inflation 반경을 바꿔 가며 이랑 사이 통과 여부를 실험.
- [ ] **S6. 웨이포인트 순찰**
  `nav2_simple_commander`(Python API)로 이랑 끝 지점들을 순서대로 도는 순찰 노드 작성.
  목표 실패·장애물 막힘이 나오면 어떻게 할지(건너뛰기, 재시도) 정해서 구현.
- [ ] **S7. 인식 연결**
  각 웨이포인트에서 카메라 영상을 받아 `cv_bridge`로 변환 → 검출 → 결과를 `visualization_msgs/Marker`로 지도 위에 표시하고 CSV로 저장.
  검출기는 예전 병해충 검출 모델이 있으면 그것을, 없으면 색 기반 검출(예: 빨간 화분)로 대신한다.
- [ ] **S8. (선택) 센서 융합 맛보기**
  `robot_localization` EKF로 바퀴 오도메트리 + IMU를 합쳐 보고, 바퀴 미끄러짐을 흉내 냈을 때 차이를 비교.
- [ ] **S9. (선택) MoveIt 2 맛보기**
  MoveIt 2 튜토리얼 데모를 띄워 "계획 → 실행" 흐름과 충돌 검사를 확인. 4단계 로봇팔과 연결되는 개념만 정리.

## 완료 기준

- 시뮬레이션에서 사람 손 없이 순찰 한 바퀴를 끝내고, 검출 결과가 지도 위 마커와 파일로 남는다.
- `map` / `odom` / `base_link` 관계와 Nav2의 주요 구성 요소를 그림으로 설명할 수 있다.

## 자가 점검 질문 (AI 없이 답하기)

1. `odom` 프레임과 `map` 프레임은 왜 둘 다 필요한가? 둘 사이 변환은 누가 발행하는가?
2. 바퀴 오도메트리만 믿고 오래 달리면 어떻게 되고, 왜 그런가?
3. 글로벌 플래너와 로컬 컨트롤러는 각각 무엇을 책임지는가? 하나만 있으면 무엇이 안 되는가?
4. costmap inflation 반경을 크게/작게 하면 좁은 이랑 사이에서 각각 무슨 일이 생기는가?
5. Nav2 노드가 lifecycle 노드로 만들어진 이유는?
6. 카메라 영상의 시각과 로봇 위치의 시각이 어긋나면 마커가 어디에 찍히는가?
7. 온실처럼 비슷한 구조가 반복되는 곳에서 SLAM·AMCL이 헷갈리기 쉬운 이유와 보완 방법은?

## 막힐 때

- Nav2 시작하기: <https://docs.nav2.org/getting_started/index.html>
- Nav2 튜토리얼: <https://docs.nav2.org/tutorials/index.html>
- slam_toolbox: <https://github.com/SteveMacenski/slam_toolbox>
- ros2_controllers의 diff_drive_controller: <https://control.ros.org/jazzy/doc/ros2_controllers/diff_drive_controller/doc/userdoc.html>
- MoveIt 2 문서: <https://moveit.picknik.ai/main/index.html> (Rolling 기준. Jazzy판 문서가 있으면 그쪽을 본다)
