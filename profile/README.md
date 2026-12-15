# 🏠 우리집

**가족의 안전과 소통을 한곳에서.**
우리집은 가족끼리 위치를 나누고, 위급할 때 SOS를 보내고, 채팅·일정·사진·용돈까지 함께 관리하는 가족 전용 앱입니다.

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 👨‍👩‍👧 가족 그룹 | 초대 코드로 가족을 만들고 모으며, 방장 위임·나가기를 관리합니다 |
| 📍 위치 공유 | 가족의 실시간 위치를 보고, 등록한 장소에 도착·출발하면 알림을 받습니다 |
| 🚨 SOS | 버튼 하나로 가족 모두에게 긴급 알림을 보냅니다 |
| 💬 채팅 | 가족 단체 채팅방에서 메시지와 사진을 주고받고, 읽음을 확인합니다 |
| 📅 캘린더 | 가족 일정과 할 일을 함께 관리하고, 전날·당일에 알림을 받습니다 |
| 🖼️ 앨범 | 가족 사진을 앨범으로 모으고 댓글을 남깁니다 |
| 💰 용돈 요청 | 자녀가 용돈을 요청하고, 보호자가 완료·거절합니다 |
| 🔔 푸시 알림 | 채팅·일정·용돈·공지 알림을 종류별로 켜고 끌 수 있습니다 |
| 🛡️ 신고·문의·공지 | 관리자 웹에서 회원·가족·신고·문의·공지를 운영합니다 |

## 저장소

| 저장소 | 설명 | 기술 |
| --- | --- | --- |
| [urijip-server](https://github.com/urijip-team/urijip-server) | 앱과 관리자 웹이 쓰는 백엔드 API 서버 | Java 25, Spring Boot 4, MySQL, AWS S3, FCM |
| [urijip-app](https://github.com/urijip-team/urijip-app) | 가족이 쓰는 모바일 앱 | Flutter |
| [urijip-web](https://github.com/urijip-team/urijip-web) | 운영자용 관리자 웹 | React |

## 기술 스택

분야 구분 없이 우리집에 쓰인 기술을 모두 모았습니다.

### 언어·프레임워크

| 기술 | 쓰는 곳 |
| --- | --- |
| Java 25 · Spring Boot 4.1 · Gradle | 서버 |
| Flutter | 모바일 앱 |
| React | 관리자 웹 |

### 서버 (Spring)

| 기술 | 용도 |
| --- | --- |
| Spring Web MVC | REST API |
| Spring WebSocket (STOMP) | 채팅·위치의 실시간 전달 |
| Spring Data JPA (Hibernate) | DB 접근 |
| Spring Validation | 요청 값 검증 |
| Spring Boot Actuator | 상태 확인·지표 |
| springdoc-openapi (Swagger UI) | API 문서 |
| Jackson 3 · Lombok | JSON 변환 · 보일러플레이트 제거 |

### 인증·보안

| 기술 | 용도 |
| --- | --- |
| Spring Security | 경로별 인증·권한 |
| JWT (jjwt) | Access 30분 · Refresh 14일 토큰 |
| BCrypt | 비밀번호 저장 |
| AES | 계좌번호 암호화 |

### 데이터베이스

| 기술 | 용도 |
| --- | --- |
| MySQL 8.4 | 로컬은 Docker, 운영은 AWS RDS |
| Flyway | 스키마 마이그레이션 |

### 파일·푸시

| 기술 | 용도 |
| --- | --- |
| AWS S3 (AWS SDK for Java 2) | 사진 저장 (비공개 버킷 + 서명 URL) |
| Thumbnailator | 사진 썸네일 생성 |
| LocalStack | 로컬·테스트에서 S3 대신 사용 |
| Firebase Cloud Messaging | 푸시 알림 |

### 테스트

| 기술 | 용도 |
| --- | --- |
| JUnit 5 · AssertJ · Mockito | 단위·통합 테스트 |
| MockMvcTester | 컨트롤러 테스트 |
| Testcontainers | 실제 MySQL·LocalStack으로 테스트 |
| ArchUnit | 패키지 구조·의존 방향 검사 |

### 모니터링·로그

| 기술 | 용도 |
| --- | --- |
| Micrometer · Prometheus | 지표 수집 |
| Micrometer Tracing (Brave) | 요청마다 `traceId` 부여 |
| Grafana Loki · Alloy | 로그 저장 · 수집 |
| Grafana | 대시보드 |

### 인프라·배포

| 기술 | 용도 |
| --- | --- |
| Docker · Docker Compose | 서버 이미지 · 로컬 MySQL·LocalStack·모니터링 |
| AWS EC2 · RDS · IAM | 운영 서버 · DB · 권한 |
| GitHub Container Registry | 서버 이미지 저장 |
| GitHub Actions | CI 빌드·테스트, 이미지 빌드, EC2 자동 배포 |

### 협업

| 기술 | 용도 |
| --- | --- |
| Git · GitHub | 브랜치 + PR 흐름 |
| Notion | 기능명세서 · API 명세서 · ERD |

## 구성

```
 모바일 앱 (Flutter) ──┐   REST · WebSocket(STOMP)
                      ├──▶ urijip-server ──▶ MySQL
 관리자 웹 (React) ────┘          │
                                 ├──▶ AWS S3 (사진)
                                 └──▶ Firebase Cloud Messaging (푸시)
```

- 서버는 `main`에 머지되면 GitHub Actions가 Docker 이미지를 만들어 [GHCR](https://github.com/orgs/urijip-team/packages)에 올리고 EC2에 배포합니다.
- 운영 서버는 Prometheus·Loki·Grafana로 지표와 로그를 모니터링합니다.

## 함께 일하는 방식

- 작업마다 `<type>/<짧은-영문-이름>` 브랜치를 만들고 PR로 합칩니다.
- 커밋 메시지와 PR 제목은 `<type>: <한국어 설명>` 형식입니다. (`feat`, `fix`, `refactor`, `test`, `docs`, `chore`)
- CI 빌드와 테스트가 통과해야 머지합니다.
