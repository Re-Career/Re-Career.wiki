## 시스템 아키텍처 다이어그램
<img width="797" height="721" alt="image" src="https://github.com/user-attachments/assets/306ceef9-eb9b-4e19-8cb7-604d036e11b2" />

## 클라우드 아키텍처 다이어그램
<img width="1283" height="622" alt="image" src="https://github.com/user-attachments/assets/6a703b48-28ea-405a-a19c-39482839f09e" />

## 폴더 구조 설명
```
Re-Career/
  ├── README.md
  ├── backend/                           # Spring Boot
  백엔드
  │   ├── build.gradle                  # Gradle 빌드 설정
  │   ├── src/main/java/com/recareer/backend/
  │   │   ├── BackendApplication.java   # 메인 애플리케이션
  │   │   ├── auth/                     # 인증/인가 관련
  │   │   │   ├── controller/           # 인증 컨트롤러
  │   │   │   ├── dto/                  # 인증 DTO
  │   │   │   ├── handler/              # OAuth2 핸들러
  │   │   │   ├── service/              # JWT, 인증 서비스
  │   │   │   └── util/                 # 인증 유틸리티
  │   │   ├── common/                   # 공통 모듈
  │   │   │   ├── entity/               # 공통 엔티티
  (지역, 회사 등)
  │   │   │   ├── service/              # S3, 음성인식
  서비스
  │   │   │   └── repository/           # 공통 레포지토리
  │   │   ├── mentor/                   # 멘토 관련
  │   │   ├── user/                     # 사용자 관련
  │   │   ├── session/                  # 멘토링 세션 관련
  │   │   ├── position/                 # 직무/포지션 관련
  │   │   ├── personality/              # 성향 태그 관련
  │   │   ├── news/                     # 뉴스 관련
  │   │   ├── feedback/                 # 피드백 관련
  │   │   └── config/                   # 설정 (Security,
  Swagger, S3)
  │   └── src/main/resources/
  │       ├── application-dev.yml       # 개발 환경 설정
  │       └── application-prod.yml      # 운영 환경 설정
  │
  └── frontend/                         # 프론트엔드
  워크스페이스
      ├── career-web/                   # Next.js 웹
  애플리케이션
      │   ├── src/
      │   │   ├── app/                  # App Router 구조
      │   │   │   ├── (tabs)/           # 탭 레이아웃 그룹
      │   │   │   ├── mentor/           # 멘토 관련 페이지
      │   │   │   ├── mentoring/        # 멘토링 관련
  페이지
      │   │   │   ├── session/          # 세션 관련 페이지
      │   │   │   └── sign-up/          # 회원가입 페이지
      │   │   ├── components/           # 재사용 가능한
  컴포넌트
      │   │   │   ├── common/           # 공통 컴포넌트
      │   │   │   ├── home/             # 홈 페이지
  컴포넌트
      │   │   │   ├── mentor/           # 멘토 관련
  컴포넌트
      │   │   │   └── my-page/          # 마이페이지
  컴포넌트
      │   │   ├── services/             # API 서비스
      │   │   │   ├── client/           # 클라이언트 사이드
   API
      │   │   │   └── server/           # 서버 사이드 API
      │   │   ├── types/                # TypeScript 타입
  정의
      │   │   └── utils/                # 유틸리티 함수
      │   └── package.json
      │
      └── career-native/                # React Native
  모바일 앱
          ├── app/                      # Expo Router 앱
          ├── components/               # React Native
  컴포넌트
          ├── hooks/                    # 커스텀 훅
          ├── ios/                      # iOS 네이티브 코드
          └── package.json
```

## 백엔드/프론트엔드 구조

## 데이터베이스 ERD