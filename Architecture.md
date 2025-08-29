## 시스템 아키텍처 다이어그램
<img width="797" height="721" alt="image" src="https://github.com/user-attachments/assets/306ceef9-eb9b-4e19-8cb7-604d036e11b2" />

## 클라우드 아키텍처 다이어그램
<img width="1283" height="622" alt="image" src="https://github.com/user-attachments/assets/6a703b48-28ea-405a-a19c-39482839f09e" />

## 폴더 구조 설명
### 백엔드

📁 전체 구조 개요
```
  backend/
  ├── src/
  │   ├── main/
  │   │   ├── java/com/recareer/backend/
  │   │   │   ├── auth/                    # 🔐 인증/인가
  │   │   │   ├── availableTime/           # ⏰ 멘토 가능 시간
  │   │   │   ├── career/                  # 💼 경력 관리
  │   │   │   ├── common/                  # 🔧 공통 기능
  │   │   │   ├── config/                  # ⚙️ 설정
  │   │   │   ├── exception/               # 🚨 예외 처리
  │   │   │   ├── feedback/                # 📝 피드백
  │   │   │   ├── mentor/                  # 👨‍🏫 멘토 관리
  │   │   │   ├── news/                    # 📰 뉴스
  │   │   │   ├── personality/             # 🎭 성격 유형
  │   │   │   ├── position/                # 💻 직무/포지션
  │   │   │   ├── response/                # 📤 응답 형식
  │   │   │   ├── session/                 # 💬 멘토링 세션
  │   │   │   ├── skill/                   # 🛠️ 기술/스킬
  │   │   │   ├── user/                    # 👤 사용자 관리
  │   │   │   └── BackendApplication.java  # 🚀 애플리케이션 진입점
  │   │   └── resources/
  │   │       ├── application-dev.yml      # 개발환경 설정
  │   │       └── application-prod.yml     # 운영환경 설정
  │   └── test/                            # 🧪 테스트 코드
  ├── build.gradle                         # 📦 의존성 관리
  ├── Dockerfile                          # 🐳 Docker 설정
  └── gradlew*                            # Gradle Wrapper
```

  🏗️ 아키텍처 패턴

  Layered Architecture (계층형 아키텍처)

```
  ┌─────────────────┐
  │   Controller    │  ← REST API 엔드포인트
  ├─────────────────┤
  │    Service      │  ← 비즈니스 로직
  ├─────────────────┤
  │   Repository    │  ← 데이터 접근
  ├─────────────────┤
  │     Entity      │  ← 데이터 모델
  └─────────────────┘
```

  패키지별 역할 분담

  - Controller: HTTP 요청/응답 처리
  - Service: 비즈니스 로직 구현
  - Repository: 데이터베이스 접근
  - Entity: JPA 엔티티 정의
  - DTO: 데이터 전송 객체

### 프론트엔드

## 데이터베이스 ERD