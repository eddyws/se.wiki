docker hub에서 jenkins image pull 받기
* docker pull jenkins/jenkins:lts

docker jenkins container 생성
* docker run -d --name jenkins-con -v $(pwd):/var/jenkins_home -p 8080:8080 -u root jenkins/jenkins:lts