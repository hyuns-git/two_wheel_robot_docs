[Capstone] Two-Wheeled Robot: micro-ROS Communication Setup1. 프로젝트 개요 및 통신 아키텍처과제명: Two-wheeled-robot control for stable patrol operations 목표: 외부 충격 시 150ms 이내에 안정 상태로 돌아오는 실시간 응답성 구현 하드웨어 구성: Raspberry Pi 4 (메인 SBC) + ESP32-S3 (하부 제어기) 통신 방식: USB 시리얼(UART)선정 사유: 무선(Wi-Fi) 통신 패킷 지연 배제 및 150ms 이내의 실시간 제어 주기 확보소프트웨어 스택: Ubuntu 22.04, ROS 2 Humble, ESP-IDF (FreeRTOS), micro-ROS 2. Raspberry Pi (Main SBC) 설정라즈베리 파이 환경에 ROS 2 Humble 및 micro-ROS Agent를 구축하는 과정입니다. 시스템 자원 최적화를 위해 GUI가 제외된 Base 버전을 사용합니다.2.1. ROS 2 Humble Base 설치Bash# 로케일 설정
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

# ROS 2 저장소 추가 및 설치
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

sudo apt update
sudo apt install ros-humble-ros-base -y

# 환경 변수 등록
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
2.2. micro-ROS Agent 워크스페이스 빌드Bash# 소스 다운로드
mkdir -p ~/microros_ws/src
cd ~/microros_ws
git clone -b humble https://github.com/micro-ROS/micro_ros_setup.git src/micro_ros_setup

# 의존성 설치 및 Agent 빌드
sudo apt update
sudo apt install python3-rosdep python3-pip python3-colcon-common-extensions -y
sudo rosdep init
rosdep update
rosdep install --from-paths src --ignore-src -y
colcon build
source install/local_setup.bash

# Agent 생성 및 컴파일
ros2 run micro_ros_setup create_agent_ws.sh
ros2 run micro_ros_setup build_agent.sh
source install/local_setup.bash
2.3. Agent 실행 검증 (UART 통신)Bash# USB 시리얼 포트 권한 부여 및 실행 (포트명은 하드웨어 연결에 따라 변동)
sudo chmod 777 /dev/ttyUSB0
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyUSB0
3. ESP32-S3 (Sub-Controller) 설정Windows 환경의 VS Code + ESP-IDF를 사용하여 하위 제어기의 micro-ROS Client 환경을 구축하는 과정입니다.3.1. ESP-IDF 프로젝트 생성 및 컴포넌트 추가VS Code에서 ESP-IDF: New Project 실행 -> sample_project 템플릿으로 빈 프로젝트 생성.주의: 프로젝트 저장 경로는 반드시 한글 및 공백이 포함되지 않은 영어 절대 경로여야 합니다. (예: C:\esp\two_wheel_robot)ESP-IDF 전용 터미널을 열고 컴포넌트 다운로드:Bashmkdir -p components
git clone -b humble https://github.com/micro-ROS/micro_ros_espidf_component.git components/micro_ros_espidf_component
3.2. 타겟 지정 및 통신 인터페이스 설정Bash# 타겟 디바이스 지정
idf.py set-target esp32s3

# 설정 메뉴 진입
idf.py menuconfig
micro-ROS Settings -> micro-ROS Transport 항목을 UART로 변경.UART TX, RX 핀 번호 지정 (추후 하드웨어 조립 완료 시 핀 맵에 맞추어 수정 예정).3.3. 초기 빌드Bashidf.py build
4. 트러블슈팅 (Troubleshooting) 기록Windows Git 경로 인식 불가: 시스템 환경 변수(PATH)에 Git 경로(C:\Program Files\Git\cmd)가 누락되었거나 터미널 캐싱 문제 발생 시, PC 재부팅 후 ESP-IDF 터미널을 실행하여 해결.ESP-IDF CMake Build Error (exit code 3221226505): Windows 사용자 계정명에 한글이 포함되어 CMake가 경로를 파싱하지 못해 발생. 프로젝트를 한글이 없는 루트 경로(예: C:\workspace\)로 이동하고 기존 build 폴더 삭제 후 재빌드하여 해결.Raspberry Pi 네트워크 패킷 지연: SSH 환경에서 타이핑이 밀리는 현상은 2.4GHz Wi-Fi 간섭 또는 칩셋 전원 관리 모드(iwconfig wlan0 power off)가 원인. 안정적인 제어 및 환경 구축을 위해 가급적 유선 LAN 연결 권장.5. 향후 계획 (To-Do)[ ] 제어용 ROS 2 커스텀 메시지(.msg) 규격 확정 (IMU, 엔코더 데이터 및 목표 자세/속도).[ ] ESP32-S3 main.c 내 FreeRTOS Task 분리 설계 (Core 0: 통신, Core 1: 150ms 주기 고속 PID 제어).[ ] Raspberry Pi 내 가상 더미(Dummy) 노드를 활용한 송수신 루프백 테스트 진행.