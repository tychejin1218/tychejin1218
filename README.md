## 백엔드 개발자 너나들이입니다

Java·Spring Boot로 백엔드를 개발합니다.
업무에서 쓰는 기술을 보일러플레이트와 예제 코드로 정리해 둡니다.

---

### 보일러플레이트

공통 응답 형식, 예외 처리, 정적 분석 설정을 미리 갖춘 Spring Boot 프로젝트 템플릿입니다.

| 저장소 | 기술 | 특징 |
|---|---|---|
| [springboot-boilerplate](https://github.com/tychejin1218/springboot-boilerplate) | Spring MVC · JPA · QueryDSL · MySQL | 공통 응답·응답 코드, 인증·권한 처리, 정적 분석 |
| [spring-webflux-boilerplate](https://github.com/tychejin1218/spring-webflux-boilerplate) | WebFlux · R2DBC · Reactive Redis · Resilience4j | 논블로킹 I/O, Circuit Breaker·Retry·Timeout |
| [kotlin-springboot-boilerplate](https://github.com/tychejin1218/kotlin-springboot-boilerplate) | Kotlin · Spring Boot 4 · Kotlin JDSL | JWT, Read/Write DataSource 분리, Testcontainers |
| [spring-react-boilerplate](https://github.com/tychejin1218/spring-react-boilerplate) | Spring Boot 4 + React 19 모노레포 | 변경된 프로젝트만 검사하는 CI 품질 게이트 |

---

### 예제 코드

기술별 연동 방법을 간단한 코드로 정리한 예제입니다.

| 주제 | 저장소 | 내용 |
|---|---|---|
| 캐시 · 분산 락 | [redis](https://github.com/tychejin1218/redis) | Redisson 분산 락, Redis Cluster, Pub/Sub, Jedis |
| 메시징 | [message-queue](https://github.com/tychejin1218/message-queue) | ActiveMQ Queue·Topic, STOMP, RabbitMQ |
| 메시징 | [springboot-kafka](https://github.com/tychejin1218/springboot-kafka) | Kafka Producer·Consumer |
| 검색 | [springboot-opensearch](https://github.com/tychejin1218/springboot-opensearch) | OpenSearch Client 연동 |
| 설정 관리 | [spring-cloud-config](https://github.com/tychejin1218/spring-cloud-config) | Config Server·Client |
| 외부 API 호출 | [springboot-restclients](https://github.com/tychejin1218/springboot-restclients) | RestTemplate, RestClient, HttpInterface |
