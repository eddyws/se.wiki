Local OS : Windows 10

Docker 설치 경로 : C:\Program Files\Docker\Docker

***
### Docker 설치
* Docker 설치파일 다운로드 : https://hub.docker.com/editions/community/docker-ce-desktop-windows/
  * 'Get Docker' 클릭

* Docker 설치
  * 'Docker Desktop Installer.exe' 실행
  * Configuration
    * Install required Windows components for WSL 2 : Check
    * Add shortcut to desktop : Check
  * 'Close and restart' 클릭

* Docker 설치 확인
  * Command 에서 `docker --version` 입력하여 버전 출력되는지 확인
    * 출력 메시지 : Docker version 20.10.7 build f0df350

***
### Trouble Shooting
1. 최초 설치 후 docker ps, docker run 명령 시 아래 에러 발생
* 에러 : `error during connect: This error may indicate that the docker daemon is not running.: Get "http://%2F%2F.%2Fpipe%2Fdocker_engine/v1.24/images/json": open //./pipe/docker_engine: The system cannot find the file specified.`
* 조치
  * Command 창에서 Docker cli 경로로 이동(`cd "C:\Program Files\Docker\Docker"`) 후 SwitchDaemon 수행(`DockerCli.exe -SwitchDaemon`)
  * 수행 결과 아래와 같이 에러 메시지 표시, 'Use Hyper-V' 클릭
  * `Install WSL using this PowerShell script (in an administrative PowerShell) and restart your computer before using Docker Desktop:
Enable-WindowsOptionalFeature -Online -FeatureName $("VirtualMachinePlatform", "Microsoft-Windows-Subsystem-Linux")`
  * Windows PowerShell 관리자 권한으로 실행 후 아래 명령어 실행
  * `Enable-WindowsOptionalFeature -Online -FeatureName $("Microsoft-Hyper-V","Containers") -All`
  * PC 재시작
  * 참고 : https://github.com/docker/for-win/issues/1825#issuecomment-433719346, https://lsjsj92.tistory.com/527


***
Docker 명령어 : https://www.yalco.kr/36_docker/
***
### Sample Project 수행
 * Sample Project workspace 생성 : C:\Users\(계정)\ 아래에 se 폴더 생성 
 * workspace에서 Clone
   * `git clone https://gitlab.com/yalco/practice-docker.git`
 * VS Code 실행, workspace 지정 : File - Open Folder
 * front end 실행
   * command에서 front end 경로(.\se\practice-docker\frontend)로 이동하여 `docker run -it node` 명령어 실행


