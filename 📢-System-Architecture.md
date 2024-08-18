![시스템 아키텍처](https://github.com/user-attachments/assets/2f73280e-08a9-4d48-b627-3e942964457f)


## 📌 DNS 구성
Route53을 통해 도메인을 등록하고, ACM을 통해 SSL/TLS 인증서를 발급합니다.
- frontend : travel.com
  - ALB : travel.com 도메인과 연결 
  - target group : frontend-tg
  - service : frontend-service(Next.js)
- backend : api.travel.com
  - ALB : api.travel.com 도메인과 연결
  - target group : backend-tg
  - service : backend-service(Spring Boot)

## 📌 Load Balancing
두개의 ALB를 통해 트래픽을 분산합니다.  
- frontend ALB : travel.com 도메인으로 들어오는 트래픽을 frontend-service로 라우팅합니다.
- backend ALB : api.travel.com 도메인으로 들어오는 트래픽을 backend-service로 라우팅합니다.

## 📌 ECS Service 구성

1. `frontend-service` : Next.js 기반의 프론트엔드 서비스
    - task definition : `frontend-task`
        - port : 3000
    - ALB
        - ALB target group : `frontend-tg`
        - health check : `/health`

2. `backend-service` : Spring Boot 기반의 백엔드 서비스
    - `springboot-service` : springboot 기반의 admin 서비스
    - task definition : `springboot-task`
        - port : 8080
    - ALB
        - ALB target group : `springboot-tg`
        - health check : `/health`

## 📌 CI/CD with Github Actions

### CI workflow
- master 브랜치에 대한 PR이 올라오면, PR에 대한 테스트를 수행합니다.

1. actions checkout
2. set up JDK
3. gradle test

### CD workflow
- master 브랜치에 push 이벤트가 발생하면, 배포를 수행합니다.

1. actions checkout
2. set up JDK
3. gradle build
4. configure AWS credentials(access key, secret key, region)
5. Login to AWS ECR
6. Build and push docker image to ECR
7. create task definition with new image
8. Deploy to ECS service