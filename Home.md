![SequenceDiagram](https://github.com/user-attachments/assets/7db55b00-d0ba-4b20-9912-f0323d7f3e73)
![ServiceMainImage](https://github.com/user-attachments/assets/07e91e0a-02c2-457c-8290-3b5335fcf0a3)
![SystemArchitecture](https://github.com/user-attachments/assets/e8b9152c-df28-4f62-9d4f-892fa37408f1)


```mermaid
    flowchart LR
      %% ─────────── 외부/CI 요소 ───────────
      client["Client(Web / Mobile)"]:::external
      github["GitHub"]:::external
      jenkins_ci["Jenkins CI/CD"]:::infra
      ecr["AWS ECR"]:::infra
      ecs["AWS ECS EC2 Cluster"]:::infra
      secrets["AWS Secret Manager"]:::infra
    
      %% ─────────── VPC 내부 ECS Task(서비스) ───────────
      subgraph vpc["VPC : ECS Tasks"]
        direction TB
        gateway_svc["Gateway"]:::service
        auth_svc["Auth"]:::service
        eureka_svc["Eureka"]:::service
        user_svc["User"]:::service
        concert_svc["Concert"]:::service
        coupon_svc["Coupon"]:::service
        reservation_svc["Reservation"]:::service
        venue_svc["Venue"]:::service
        payment_svc["Payment"]:::service
        admin_svc["Admin"]:::service
      end
    
      %% ─────────── 데이터 소스 ───────────
      postgres_db[(PostgreSQL)]:::datastore
      redis_cache[(Redis)]:::datastore
      kafka_bus[(Apache Kafka)]:::datastore
    
      %% ─────────── 모니터링 / 로깅 ───────────
      prometheus["Prometheus"]:::infra
      grafana["Grafana"]:::infra
      zipkin["Zipkin"]:::infra
      filebeat["Filebeat"]:::infra
      elk["ELK(ES + Kibana + Logstash)"]:::infra
    
      %% ─────────── 클라이언트 흐름 ───────────
      client -->|HTTP| gateway_svc
    
      %% ─────────── 게이트웨이 → 서비스 호출 ───────────
      gateway_svc --> auth_svc
      gateway_svc --> user_svc
      gateway_svc --> concert_svc
      gateway_svc --> coupon_svc
      gateway_svc --> reservation_svc
      gateway_svc --> venue_svc
      gateway_svc --> payment_svc
      gateway_svc --> admin_svc
    
      %% ─────────── 서비스 디스커버리 등록 ───────────
      gateway_svc -.-> eureka_svc
      auth_svc    -.-> eureka_svc
      user_svc    -.-> eureka_svc
      concert_svc -.-> eureka_svc
      coupon_svc  -.-> eureka_svc
      reservation_svc -.-> eureka_svc
      venue_svc   -.-> eureka_svc
      payment_svc -.-> eureka_svc
      admin_svc   -.-> eureka_svc
    
      %% ─────────── 데이터 접근 ───────────
      auth_svc --> postgres_db
      user_svc --> postgres_db
      concert_svc --> postgres_db
      coupon_svc --> postgres_db
      reservation_svc --> postgres_db
      venue_svc --> postgres_db
      payment_svc --> postgres_db
      admin_svc --> postgres_db
    
      user_svc --> redis_cache
      concert_svc --> redis_cache
      reservation_svc --> redis_cache
    
      %% ─────────── 이벤트 소싱 ───────────
      user_svc -- pub/sub --> kafka_bus
      concert_svc -- pub/sub --> kafka_bus
      payment_svc -- pub/sub --> kafka_bus
    
      %% ─────────── 옵저버빌리티 ───────────
      gateway_svc --> prometheus
      auth_svc    --> prometheus
      gateway_svc -->|traces| zipkin
      gateway_svc -->|logs| filebeat
      filebeat --> elk
      prometheus --> grafana
    
      %% ─────────── CI/CD 플로우 ───────────
      github --> jenkins_ci
      jenkins_ci --> ecr
      jenkins_ci --> ecs
      ecr --> ecs
      secrets --> ecs
    
      %% ─────────── 스타일 정의 ───────────
      classDef service   fill:#c6f6d5,stroke:#2f855a,stroke-width:1px
      classDef datastore fill:#fed7d7,stroke:#c53030,stroke-width:1px
      classDef external  fill:#e2e8f0,stroke:#4a5568,stroke-width:1px
      classDef infra     fill:#faf089,stroke:#d69e2e,stroke-width:1px
    
```