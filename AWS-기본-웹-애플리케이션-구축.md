https://aws.amazon.com/ko/getting-started/hands-on/build-web-app-s3-lambda-api-gateway-dynamodb/module-one/?e=gs2020&p=build-a-web-app-intro
***
index.html 생성

index.html zip 파일로 생성

AWS Amplify Console 접속 : https://us-west-2.console.aws.amazon.com/amplify/home?region=us-west-2#/

Get started - Deliver - Get started 선택 - deploy witout git provider - zip 파일 drag and drop

아래 링크에서 확인 가능

https://dev9659.ddvdxkyqvnx2y.amplifyapp.com

AWS Amplify Console - 도메인 관리 - identity10.com 연결

* 바로 적용되진 않음(SSL configuration 단계, 5분만에 끝남)
   * `We validated that the CNAME record exists in your DNS file. We will now verify ownership of the domain. If this takes longer than 8 hours, please create an issue in our GitHub issue tracker.`
   * `DNS 파일에 CNAME 레코드가 있는지 확인했습니다. 이제 도메인의 소유권을 확인하겠습니다. 8시간 이상 걸리는 경우 GitHub 발행 추적기에서 문제를 생성하십시오.`
* Domain Activation 단계
  * `We verified domain ownership. We are propagating your custom domain to our global content delivery network which could take up to 30 minutes.`
  * `도메인 소유권을 확인했습니다. NAT은 최대 30분이 소요될 수 있는 글로벌 콘텐츠 제공 네트워크에 사용자 지정 도메인을 전파합니다.`
* root domain은 https://identity10.com 이고 하위 도메인으로 https://identity10.com/dev9659 연결했는데 내일 동작하는지 확인!