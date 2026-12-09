# hakafka — Home Assistant IoT Event & Raspberry Pi Telemetry Consumer

> **Home Assistant OS**에서 발행한 IoT 디바이스 상태 및 **Raspberry Pi 32-bit 전력 Throttling 메트릭**을 **Apache Kafka**로 실시간 수집·파싱하여 **MySQL**에 적재하는 **Spring Boot 3.4** 기반 컨슈머 서버입니다.

> [!NOTE]
> 전체 구현 소스코드(`KafkaConsumer`, `RaspberryPiFacade`, `RaspberryPiService`, `IotClient`, `Dockerfile`, `docker-compose.yml`)는 **[`dev` 브랜치](https://github.com/J-Yong99/hakafka/tree/dev)**에 위치해 있습니다.

---

## 개요

온프레미스 AIoT 환경에서 Home Assistant에 연결된 다수의 스마트 기기 상태와 엣지 노드(Raspberry Pi)의 하드웨어 이상 징후(전압 부족, CPU 주파수 제한, 과열 스로틀링 등)를 안정적으로 수집·이력화하기 위해 구축한 이벤트 스트리밍 컨슈머 애플리케이션입니다.

### 핵심 구현 포인트
- **Kafka 기반 이벤트 수집:** 3-Partition / 3-Replica Kafka 클러스터의 `home_assistant_test_jy` 토픽을 구독해 Home Assistant 엔티티 상태 변경 이벤트를 비동기 수신
- **Facade 패턴 기반 메시지 라우팅 (`RaspberryPiFacade`):** 수신된 `entity_id` 접두사(`raspberry_pi_*`)에 따라 **라즈베리파이 하드웨어 진단 파이프라인**과 **일반 IoT 엔티티 저장 파이프라인**을 분리 처리
- **32-bit 전력 상태 비트마스크 파싱 (`RaspberryPiService`):** Raspberry Pi 펌웨어의 `get_throttled` 16진수 상태값을 비트 연산(`&`)으로 디코딩하여 현재/과거 8가지 하드웨어 이상 플래그(`ThrottlingStatus`)로 구조화
- **컨테이너 기반 배포 (`Docker Compose`):** Spring Boot 3.4(Java 23) 애플리케이션과 MySQL 8.0을 Healthcheck 의존성 기반 Docker Compose로 패키징

---

## 시스템 아키텍처

```mermaid
flowchart LR
    RPi["Raspberry Pi / IoT Devices<br/>(get_throttled · Memory · Switch 5s scan)"] --> HA["Home Assistant OS"]
    HA -->|"Publish (JSON)"| Kafka["Apache Kafka<br/>(topic: home_assistant_test_jy<br/>3 Partitions · 3 Replicas)"]
    Kafka -->|"Subscribe (group: spring-group)"| Consumer["Spring Boot Consumer<br/>(KafkaConsumer)"]
    Consumer --> Facade["RaspberryPiFacade"]
    Facade -->|"raspberry_pi_*"| RPiSvc["RaspberryPiService<br/>(32-bit 비트마스크 디코딩)"]
    Facade -->|"General IoT Entity"| GenSvc["GeneralEntityMessageService"]
    RPiSvc --> DB[("MySQL 8.0<br/>(IotEntity)")]
    GenSvc --> DB
```

---

## 32-bit Raspberry Pi Throttling 비트마스크 파싱

Raspberry Pi의 `/sys/devices/platform/soc/soc:firmware/get_throttled` 출력값을 `RaspberryPiService.analyzeStatus()`에서 비트 연산으로 파싱합니다.

| Bit | Mask | 필드명 (`ThrottlingStatus`) | 의미 |
| :---: | :--- | :--- | :--- |
| `0` | `0b1` | `underVoltage` | 현재 전압 부족 발생 |
| `1` | `0b10` | `frequencyCapped` | 현재 ARM CPU 주파수 제한 |
| `2` | `0b100` | `currentlyThrottled` | 현재 성능 스로틀링 발생 |
| `3` | `0b1000` | `temperatureLimit` | 현재 온도 한계 도달(과열) |
| `16` | `0b1_0000_0000_0000_0000` | `underVoltageOccurred` | 과거 전압 부족 이력 |
| `17` | `0b10_0000_0000_0000_0000` | `frequencyCappedOccurred` | 과거 주파수 제한 이력 |
| `18` | `0b100_0000_0000_0000_0000` | `throttlingOccurred` | 과거 스로틀링 이력 |
| `19` | `0b1000_0000_0000_0000_0000` | `temperatureLimitOccurred` | 과거 과열 이력 |

---

## 기술 스택

- **Language / Framework:** Java 23, Spring Boot 3.4.1, Spring Data JPA, Spring Kafka, Spring Cloud OpenFeign (`2024.0.0`)
- **Messaging & IoT:** Apache Kafka, Home Assistant OS
- **Database & Infra:** MySQL 8.0, Docker, Docker Compose

---

## 주요 패키지 구조 (`dev` 브랜치 기준)

```text
src/main/java/home/jyong/hakafka/
├── config/          # KafkaConfig, FeignClientConfig
├── consumer/        # KafkaConsumer (@KafkaListener)
├── controller/      # KafkaController (테스트용 메시지 발행 API)
├── facade/          # RaspberryPiFacade (엔티티 유형별 처리 라우팅)
├── feign/           # IotClient (OpenFeign 외부 IoT 연동 클라이언트)
├── iotEntity/       # IotEntity, IotEntityRepository
├── mapper/          # EntityMapper
├── pojo/            # EntityMessage, EntityAttributes, EntityContext, ThrottlingStatus
└── service/         # RaspberryPiService, GeneralEntityMessageService, KafkaProducer
```

---

## 실행 방법

```bash
git clone -b dev https://github.com/J-Yong99/hakafka.git
cd hakafka
docker compose up -d --build
```
