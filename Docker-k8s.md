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
### Sample Project 수행
* Reference : https://www.yalco.kr/36_docker/
* Sample Project workspace 생성 : C:\Users\(계정)\ 아래에 se 폴더 생성 
* workspace에서 Clone
  * `git clone https://gitlab.com/yalco/practice-docker.git`
* VS Code 실행, workspace 지정 : File - Open Folder
* Docker Image Pull : command에서 `docker run -it node` 명령어 실행
  * docker hub에서 가져와서 node cli가 실행됨(local에 image가 없으면 hub에서 받아옴)
* Docker Build: command에서 front end 경로(.\se\practice-docker\frontend)로 이동하여 아래 명령어 실행
  * `docker build -t frontend-img .`
    * frontend-img 라는 이름으로 .\se\practice-docker\frontend 경로의 Dockerfile을 build하여 Image 생성하는 것
    * Dockerfile에 지정한 명령어들이 실행됨(앞서 pull 받은 node iamge를 base로 http-server를 추가했고, 이미지의 홈 디렉토리, 실행(run) 시 http-server가 실행되도록 명령어가 정의되어 있음   
* Docker Run(frontend) : Command에서 frontend 경로(.\se\practice-docker\frontend)로 이동하여 아래 명령어 실행
  * `docker run --name frontend-con -v $(pwd):/home/node/app -p 8080:8080 frontend-img`
    * 'frontend-img' docker image를 사용하여 'frontend-con' 라는 이름의 docker container를 실행함
    * `-v $(pwd):/home/node/app` : 현재 위치의 파일들을 container 내부의 /home/node/app 경로와 연결
    * -p 8080:8080 : 앞의 포트 번호가 container의 포트 번호, 뒤의 포트 번호가 현재 실행되는 PC 포트 번호(여러 container를 다른 포트로 실행 시 뒤의 포트만 변경)
    * powershell에서 실행 시 `$(pwd)` 대신 `{pwd}`로 사용
  * http://127.0.0.1:8080/ 접속 시 http-server가 실행중임을 확인할 수 있음
* Docker Container 모두 중지 : `docker stop $(docker ps -aq)`
* Docker Container 모두 삭제 : `docker rm $(docker ps -aq)`
* Docker Image 모두 삭제 : `docker image prune -a`
* Docker Container 지정 삭제 : `docker rm {container-id}`
* Docker Image 지정 삭제 : `docker rmi {iamge-id}`

* database 부분 실습 : Command에서 database 경로(.\se\practice-docker\database)로 이동하여 아래 명령어 실행
   * `docker build -t database-img .`
    * database-img 라는 이름으로 .\se\practice-docker\database 경로의 Dockerfile을 build하여 Image 생성하는 것
    * Dockerfile에 지정한 명령어들이 실행됨(mysql iamge를 base로 mysql config 지정하고 미리 작성된 script들을 복사)
    * 최초 실행 시 미리 pull 받은 mysql image가 없기 때문에 docker hub에서 pull 받음
   * `docker run --name database-con -p 3306:3306 database-img`
  * MySQL Client로 접속해서 동작 확인
  * `docker run --name database-con -p 3306:3306 -d database-img`
    ** -d 명령어도 background에서 daemon으로 실행되도록 할 수 있다.
* backend 부분도 동일한 방식으로 진행 가능
* docker-compose
  * backend, database, frontend 각각의 docker container를 만들고 각 docker container 간의 연결이 가능하도록 미리 구성해두는 거시적인 설계도
* Linux에서 실습할 때는 `sudo apt-get docker`, `sudo apt-get docker-compose`로 설치하고, sudo docker-compose up 이후에 작업하면됨

***
### 개념
* node 처럼 library 최초 실행(`docker run -it node`) 시 docker hub에서 pull 받아서 local에 node container를 만든다.
* 그리고 다음 실행부터는 이미 node container가 있으므로 다시 pull 받지 않고 local의 node conatiner를 사용함.

***
Docker 명령어 : https://www.yalco.kr/36_docker/

***
### Trouble Shooting
1. 최초 설치 후 docker ps, docker run 명령 시 아래 에러 발생
* 에러 메시지 : `error during connect: This error may indicate that the docker daemon is not running.: Get "http://%2F%2F.%2Fpipe%2Fdocker_engine/v1.24/images/json": open //./pipe/docker_engine: The system cannot find the file specified.`
* 원인 : Windows Hyper-V, Containers 사용 설정이 되지 않음
* 조치
  * Windows PowerShell 관리자 권한으로 실행 후 아래 명령어 실행
  * `Enable-WindowsOptionalFeature -Online -FeatureName $("Microsoft-Hyper-V","Containers") -All`
  * PC 재시작
* 결과 : 문제 해결됨

2. docker run -it node` 명령어 실행 시 Error 발생(docker download node library pull error)
* 에러 메시지 : docker: no matching manifest for windows/amd64 10.0.19042 in the manifest list entries.
* 원인 : Windows container mode를 사용하고 있어서 발생하는 문제
* 조치 : 우측 하단 system tray에서 우클릭하여 'Switch to Linux Containers...' 클릭
* 참고 : https://stackoverflow.com/questions/48066994/docker-no-matching-manifest-for-windows-amd64-in-the-manifest-list-entries
* 결과 : 문제 해결됨
