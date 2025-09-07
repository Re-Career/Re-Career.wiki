## 시스템 아키텍처 다이어그램
<img width="797" height="721" alt="image" src="https://github.com/user-attachments/assets/306ceef9-eb9b-4e19-8cb7-604d036e11b2" />

## 클라우드 아키텍처 다이어그램
<img width="1283" height="622" alt="image" src="https://github.com/user-attachments/assets/6a703b48-28ea-405a-a19c-39482839f09e" />

## 플로우차트
![Re:Career 시스템 아키텍처](https://github.com/Re-Career/Re-Career/blob/main/diagram.png?raw=true)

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

📁 전체 구조 개요

```
frontend/
├── career-web/
│   ├── src/
│   │   ├── app/                      # 🎯 Next.js App Router
│   │   │   ├── (tabs)/              # 🏠 메인 탭 페이지
│   │   │   ├── actions/             # 🔄 서버 액션
│   │   │   ├── api/                 # 🌐 API 라우트
│   │   │   ├── login/               # 🔐 로그인
│   │   │   ├── mentor/              # 👨‍🏫 멘토
│   │   │   ├── news/                # 📰 뉴스
│   │   │   ├── oauth2/              # 🔑 OAuth 처리
│   │   │   ├── position-detail/     # 💼 직무 상세
│   │   │   ├── session/             # 💬 세션
│   │   │   ├── sessions/            # 📋 세션 목록
│   │   │   ├── settings/            # ⚙️ 설정
│   │   │   └── sign-up/             # ✍️ 회원가입
│   │   ├── components/              # 🧩 재사용 컴포넌트
│   │   │   ├── common/              # 🔧 공통 컴포넌트
│   │   │   ├── home/                # 🏠 홈 화면
│   │   │   ├── layout/              # 📐 레이아웃
│   │   │   ├── matching/            # 🤝 매칭
│   │   │   ├── mentor/              # 👨‍🏫 멘토 관련
│   │   │   ├── my-page/             # 👤 마이페이지
│   │   │   ├── settings/            # ⚙️ 설정
│   │   │   └── sign-up/             # ✍️ 회원가입
│   │   ├── hooks/                   # 🎣 커스텀 훅
│   │   ├── lib/                     # 📚 라이브러리
│   │   │   ├── constants/           # 📊 상수
│   │   │   ├── middleware/          # 🛡️ 미들웨어
│   │   │   └── utils/               # 🔧 유틸리티
│   │   ├── services/                # 🌐 API 서비스
│   │   │   ├── client/              # 💻 클라이언트 서비스
│   │   │   └── server/              # 🖥️ 서버 서비스
│   │   ├── store/                   # 🗃️ 상태 관리
│   │   └── types/                   # 📝 타입 정의
│   ├── public/                      # 📁 정적 파일
│   ├── package.json                 # 📦 의존성 관리
│   ├── next.config.ts              # ⚙️ Next.js 설정
│   └── tsconfig.json               # 🔧 TypeScript 설정
└── package.json                     # 📦 워크스페이스 설정
```

🏗️ 아키텍처 패턴

Component-Based Architecture (컴포넌트 기반 아키텍처)

```
┌─────────────────┐
│      Pages      │  ← Next.js App Router 페이지
├─────────────────┤
│   Components    │  ← 재사용 가능한 UI 컴포넌트
├─────────────────┤
│     Hooks       │  ← 커스텀 로직 훅
├─────────────────┤
│    Services     │  ← API 통신 레이어
├─────────────────┤
│     Store       │  ← 전역 상태 관리
└─────────────────┘
```

패키지별 역할 분담

- **app**: Next.js App Router 페이지 및 라우팅
- **components**: 재사용 가능한 UI 컴포넌트
- **hooks**: 커스텀 훅 (비즈니스 로직)
- **services**: API 통신 및 외부 서비스 연동
- **store**: Zustand 기반 전역 상태 관리
- **types**: TypeScript 타입 정의



## 데이터베이스 ERD

```mermaid
erDiagram
    %% 사용자 도메인
    User {
        Long id PK
        String name
        String email UK
        String role "MENTOR/MENTEE"
        String profileImageUrl
    }

    %% 멘토 프로필 도메인
    Mentor {
        Long id PK
        String description "간단소개"
        String introduction "상세소개"
        Boolean isVerified "인증여부"
        Integer experience "경력년수"
    }

    MentorCareer {
        Long id PK
        String company "회사명"
        String position "직책"
        Date startDate
        Date endDate
        Boolean isCurrent "현재재직"
    }

    MentorSkill {
        Long id PK
    }

    Skill {
        Long id PK
        String name "기술명"
    }

    %% 세션 및 예약 도메인
    Session {
        Long id PK
        DateTime sessionTime "세션시간"
        String status "REQUESTED/CONFIRMED/CANCELED/COMPLETED"
        String menteeFeedback "멘티피드백"
        String summary "세션요약"
    }

    AvailableTime {
        Long id PK
        DateTime availableTime "가용시간"
        Boolean isBooked "예약여부"
    }

    MentorFeedback {
        Long id PK
        Integer rating "평점1-5"
        String comment "피드백내용"
        Boolean isVisible "공개여부"
    }

    %% 분류 및 참조 도메인
    Position {
        Long id PK
        String name "직무명"
        Integer trendRank "트렌드순위"
        String category "카테고리"
    }

    Company {
        Long id PK
        String name "회사명"
    }

    Province {
        Long id PK
        String name "도/시"
    }

    City {
        Long id PK
        String name "시/군/구"
    }

    PersonalityTag {
        Long id PK
        String name "성격태그"
    }

    UserPersonalityTag {
        Long id PK
    }

    %% 콘텐츠 도메인
    News {
        Long id PK
        String title "제목"
        String description "설명"
        String url "뉴스링크"
        String category "카테고리"
    }

    %% 핵심 관계
    User ||--o| Mentor : "멘토등록"
    User ||--o{ Session : "세션신청"
    User }o--|| Province : "거주지역"
    User }o--|| City : "거주도시"

    %% 멘토 프로필 관계
    Mentor ||--o{ MentorCareer : "경력이력"
    Mentor ||--o{ MentorSkill : "보유기술"
    Mentor }o--|| Position : "전문직무"
    Mentor }o--|| Company : "소속회사"
    MentorSkill }o--|| Skill : "기술정보"

    %% 세션 관계
    Mentor ||--o{ Session : "세션제공"
    Mentor ||--o{ AvailableTime : "가용시간"
    Mentor ||--o{ MentorFeedback : "받은피드백"
    User ||--o{ MentorFeedback : "작성피드백"

    %% 지역 관계
    Province ||--o{ City : "하위도시"

    %% 성격태그 관계
    User ||--o{ UserPersonalityTag : "성격매칭"
    PersonalityTag ||--o{ UserPersonalityTag : "태그정보"
```