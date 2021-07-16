Local OS : Windows 10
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
  * Command 에서 docker --version 입력하여 버전 출력되는지 확인
    * 출력 메시지 : Docker version 20.10.7 build f0df350
***
Docker 명령어 : https://www.yalco.kr/36_docker/
***
### Sample Project 수행
 * Sample Project workspace 생성 : C:\Users\(계정)\ 아래에 se 폴더 생성 
 * workspace에서 Clone : git clone https://gitlab.com/yalco/practice-docker.git
 * VS Code 실행, workspace 지정 : File - Open Folder
 * front end 실행
   * command에서 front end 경로(.\se\practice-docker\frontend)로 이동하여 docker run -it node 명령어 실행


