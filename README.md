# Minilog GraphQL with Docker

Spring Boot와 GraphQL로 구현한 마이크로블로그 API를 Docker로 컨테이너화하고 AWS에 배포한 프로젝트입니다.

기존 Minilog GraphQL의 사용자, 게시글, 팔로우, 피드, JWT 인증 기능을 유지하면서  
Spring Profile을 이용한 환경 분리와 Docker, AWS RDS, ECR, ECS(Fargate)를 적용했습니다.

## 개발 환경

- Java 21
- Spring Boot 4.1.0
- Gradle
- Spring Data JPA
- Spring Security
- Spring for GraphQL
- JWT
- MySQL 8
- Docker
- AWS RDS
- AWS ECR
- AWS ECS / Fargate
- Swagger UI
- GraphiQL
- JUnit 5
- Testcontainers

## 주요 기능

- REST API 및 GraphQL Query / Mutation
- JWT 기반 인증 및 인가
- 사용자 / 게시글 / 팔로우 / 피드 기능
- Spring Profile을 이용한 dev / prod 환경 분리
- Docker Image 생성 및 Container 실행
- Amazon RDS MySQL 연동
- Amazon ECR에 Docker Image 저장
- Amazon ECS / Fargate를 이용한 애플리케이션 배포
- 환경변수를 이용한 DB 및 JWT 설정 관리

## 배포 구조

```text
Spring Boot
    ↓ Gradle Build
JAR
    ↓ Docker Build
Docker Image
    ↓ Push
Amazon ECR
    ↓
Amazon ECS
    ↓
AWS Fargate
    ↓
Spring Boot Container
    ↓ JDBC
Amazon RDS MySQL
```

## 환경 설정

로컬 개발 환경과 AWS 운영 환경을 Spring Profile로 분리했습니다.

```text
application.properties
→ 공통 설정

application-dev.properties
→ 로컬 개발 환경

application-prod.properties
→ AWS 운영 환경
```

운영 환경의 DB 정보와 JWT Secret은 ECS Task Definition의 환경변수로 전달합니다.

```text
SPRING_DATASOURCE_URL
SPRING_DATASOURCE_USERNAME
SPRING_DATASOURCE_PASSWORD
JWT_SECRET
```

## 로컬 실행

프로젝트를 빌드합니다.

```bash
SPRING_PROFILES_ACTIVE=dev JWT_SECRET=test-secret-key gradle build
```

Docker Image를 생성합니다.

```bash
docker build -t minilog-graphql:latest .
```

로컬 환경에서 Container를 실행합니다.

```bash
docker run \
  -e SPRING_PROFILES_ACTIVE=dev \
  -e JWT_SECRET=test-secret-key \
  --network="host" \
  minilog-graphql
```

### 로컬 API 테스트

```text
Swagger UI
http://localhost:8080/swagger-ui/index.html

GraphiQL
http://localhost:8080/graphiql
```

## AWS 배포

Docker Image를 Amazon ECR에 Push한 뒤 ECS Fargate에서 실행합니다.

```text
Docker Image
↓
Amazon ECR
↓
ECS Task Definition
↓
ECS Service
↓
Fargate Task
↓
Spring Boot Container
```

ECS Task Definition에는 다음 운영 환경 설정을 전달합니다.

```text
SPRING_PROFILES_ACTIVE=prod
SPRING_DATASOURCE_URL
SPRING_DATASOURCE_USERNAME
SPRING_DATASOURCE_PASSWORD
JWT_SECRET
```

운영 데이터베이스는 Amazon RDS MySQL을 사용합니다.

### 배포 API 테스트

실행 중인 ECS Task의 Public IP를 이용합니다.

```text
Swagger UI
http://<PUBLIC_IP>:8080/swagger-ui/index.html

GraphiQL
http://<PUBLIC_IP>:8080/graphiql
```

## 학습 내용

- Docker Image와 Container의 개념
- Dockerfile을 이용한 Spring Boot 컨테이너화
- Spring Profile을 이용한 개발 / 운영 환경 분리
- 환경변수를 이용한 운영 설정 관리
- Amazon RDS를 이용한 운영 MySQL 구성
- Amazon ECR을 이용한 Docker Image 관리
- Amazon ECS / Fargate를 이용한 Container 배포
- Spring Boot 애플리케이션의 Docker 및 AWS 배포 과정

## 참고

이 프로젝트는 『스프링 부트 개발자 온보딩 가이드』의 예제를 참고하여 학습 목적으로 구현했습니다.

교재의 예제를 기반으로 하되, 현재 학습 환경에 맞게 다음 사항을 변경하여 진행했습니다.

- Spring Boot 3 → Spring Boot 4.1.0
- Spring Boot 버전 변경에 따른 GraphQL 의존성 및 일부 코드 수정
- `openjdk:21-jdk-slim` → `eclipse-temurin:21-jdk-jammy`