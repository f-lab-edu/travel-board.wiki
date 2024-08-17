
![system-architecture (1)](https://github.com/user-attachments/assets/4e1e6aaa-e9a7-4356-9daf-81cb6dbdac8b)



## 📌 CI/CD with Github Actions

### CI workflow
master 브랜치에 대한 PR이 올라오면, 테스트를 수행합니다. 

1. actions checkout
2. set up JDK 
3. gradle test

### CD workflow
master 브랜치에 push 이벤트가 발생하면, 배포를 수행합니다.

1. actions checkout
2. set up JDK
3. gradle build
4. configure AWS credentials(access key, secret key, region)
5. Login to AWS ECR
6. Build and push docker image to ECR
7. create task definition with new image
8. Deploy to ECS service

## 📌 ECS Service 구성 
1. `node-middleware-service` : node.js 기반의 미들웨어 서비스
    - task definition : `node-middleware-task`
    - task count : 2
    - ALB
        - ALB target group : `nodejs-middleware-tg`
        - health check : `/health`
    - port : 3000
2. `springboot-user-service` : springboot 기반의 user 서비스
    - task definition : `springboot-user-task`
    - task count : 2
    - ALB
        - ALB target group : `springboot-user-tg`
        - health check : `/api/health`
    - port : 8080
3. `springboot-admin-service` : springboot 기반의 admin 서비스
    - task definition : `springboot-admin-task`
    - task count : 2
    - ALB
        - ALB target group : `springboot-admin-tg`
        - health check : `/api/admin/health`
    - port : 8081

## 📌 Load Balancing
로드 밸런싱은 기본적으로 ALB가 모든 트래픽의 중심에서 분산을 담당합니다. 

### 라우팅 전략 
현재 서비스는 헤더 기반 라우팅과 경로 기반 라우팅을 사용하고 있습니다. 

#### 헤더 기반 라우팅 
1. 헤더에 `X-Use-Middleware: true`가 포함되어 있는 경우 `node-middleware-service`로 라우팅합니다.
2. 헤더에 `X-Admin-Access: true`가 포함되어 있는 경우 `springboot-admin-service`로 라우팅합니다.
3. 그 외의 경우 `springboot-user-service`로 라우팅합니다.

#### 경로 기반 라우팅
1. `/api/**`로 시작하는 경로는 `springboot-user-service`로 라우팅합니다. 
   - `/api/**`로 시작하더라도 헤더에 `X-Use-Middleware: true`가 포함되어 있는 경우 `node-middleware-service`로 라우팅
2. `/api/admin/**`로 시작하는 경로는 `springboot-admin-service`로 라우팅합니다.
3. 그 외 경로(`/`, `/sitemap.xml`, `robots.txt` 등 서버사이드 랜더링, 정적 리소스)는 `node-middleware-service`로 라우팅합니다.

### 미들웨어와 원서버의 상호작용 
- `node-middleware-service`는 클라이언트와 `springboot-user-service`의 중간에서 요청을 전처리한 후, 필요에 따라 원 서버에 프록시 요청을 전달합니다.
- 예를 들어 access-token과 refresh-token의 관리를 담당합니다. 클라이언트에게는 Set-cookie를 Secure 속성을 포함하여 토큰을 전달하고 원 서버에는 Authorization 헤더에 토큰을 포함하여 요청을 전달합니다. 

#### 미들웨어에서 헤더를 조작한 후 ALB로 프록시 
1. 클라이언트에서 받은 요청 헤더에 `X-Use-Middleware: true`가 포함되어 있는 경우, 헤더를 기반으로 `node-middleware-service`로 라우팅합니다.
2. `node-middleware-service`에서 요청에 대한 전처리를 마치면, `X-Use-Middleware: true`를 제거하고, 필요한 다른 헤더(Authorization)를 추가합니다. 
3. ALB를 통해 `springboot-user-service`로 프록시 요청을 전달합니다.
4. 이를 통해 ALB에서 미들웨어에서 처리되더라도 라운드 로빈 방식으로 트래픽을 분산할 수 있고 클라이언트 요청을 처리하는 것 처럼 원서버가 요청을 처리할 수 있습니다.

### 타겟 그룹 설정 
1. `nodejs-middleware-tg` : `node-middleware-service`의 task를 포함 
2. `springboot-user-tg` : `springboot-user-service`의 task를 포함
3. `springboot-admin-tg` : `springboot-admin-service`의 task를 포함

- 타겟 그룹을 설정해 두면 ALB는 트래픽을 라운드 로빈 방식으로 타겟 그룹에 포함된 ECS task로 트래픽을 자동으로 분산합니다. 

## 📌 DNS 구성 
Route53을 통해 도메인을 등록하고, ACM을 통해 SSL/TLS 인증서를 발급합니다.

- frontend: travel.com
  - 정적 리소스용 S3 버킷을 생성하고, 정정 웹 사이트 호스팅을 활성화합니다.
  - route53에서 travel.com Hosted Zone을 생성하고, travel.com 도메인을 등록합니다. 
  - ACM에서 travel.com 도메인에 대한 SSL/TLS 인증서를 발급합니다.
  - S3 버킷을 travel.com 도메인에 연결합니다.
- backend: api.travel.com
  - ALB를 생성하고, ACM에서 api.travel.com 도메인에 대한 SSL/TLS 인증서를 발급합니다.
  - route53에서 api.travel.com Hosted Zone을 생성하고, api.travel.com 도메인을 등록합니다.
  - ALB의 DNS를 api.travel.com 도메인에 연결합니다.

