# SureFix Lite — Eureka Service Registry

| | |
|---|---|
| **Student Name** | Shehan Anujaya |
| **Student Number** | __STUDENT_NUMBER__ |
| **Slack Handle** | __SLACK_HANDLE__ |
| **GCP Project ID** | `surefix-eca` |

## Project Description
Netflix **Eureka** service registry for SureFix Lite. All platform components and microservices
register here; the API Gateway and run-service resolve service names through it
(`lb://bug-service`). On GCP two instances run in different zones behind an internal load balancer
(`http://eureka.surefix.internal:8761`) and replicate registrations to each other (`EUREKA_PEER=true`).

Part of the [platform parent repository](https://github.com/shehan-anujaya/surefix-platform).

## Technology Stack
Java 25 · Spring Boot 4.0.8 · Spring Cloud Netflix Eureka Server 2025.1.3 · Actuator · PM2

## Setup / Getting Started
```bash
mvn spring-boot:run                       # dashboard: http://localhost:8761
# environment variables
#   EUREKA_PEER   true = register with / replicate to peers (default false)
#   EUREKA_URL    peer URL, default http://localhost:8761/eureka/
mvn -DskipTests package                   # target/eureka-server.jar
```
The dashboard is also reachable through the gateway at `/registry`.
