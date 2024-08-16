![system-architecture](https://github.com/user-attachments/assets/a915b619-f350-44b4-baff-f493971b5b2a)  


## 📌 CI/CD with Github Actions

### CI workflow
master 브랜치에 PR이 올라오면, PR에 대한 테스트를 수행합니다. 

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
3. 그 외 경로(`/`, `/static/*` 등 서버사이드 랜더링, 정적 리소스)는 `node-middleware-service`로 라우팅합니다.

### 미들웨어와 원서버의 상호작용 
- `node-middleware-service`는 클라이언트와 `springboot-user-service`의 중간에서 요청을 전처리하거나 후처리합니다.
- 예를 들어 access-token과 refresh-token의 관리를 담당합니다. 클라이언트에게는 Set-cookie를 Secure 속성을 포함하여 토큰을 전달하고 원 서버에는 Authorization 헤더에 토큰을 포함하여 요청을 전달합니다. 

### 타겟 그룹 설정 
1. `nodejs-middleware-tg` : `node-middleware-service`의 task를 포함 
2. `springboot-user-tg` : `springboot-user-service`의 task를 포함
3. `springboot-admin-tg` : `springboot-admin-service`의 task를 포함

- 타겟 그룹을 설정해 두면 ALB는 트래픽을 라운드 로빈 방식으로 타겟 그룹에 포함된 ECS task로 트래픽을 자동으로 분산합니다. 