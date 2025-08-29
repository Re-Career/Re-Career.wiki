## API 엔드포인트 목록

- https://re-career.onrender.com/swagger-ui/index.html#/

## 인증 방식 (OAuth, JWT)
**1. 인증 아키텍처 개요**

  Re-Career는 OAuth2 + JWT 하이브리드 방식을 사용합니다.

  [사용자] → [카카오 OAuth2] → [Spring Security] → [JWT 토큰 발급] → [클라이언트 저장]

  핵심 구성요소

  - OAuth2: 카카오 로그인을 통한 초기 인증
  - JWT: 이후 API 호출을 위한 토큰 기반 인증
  - Spring Security: 전체 보안 프레임워크

**2. 인증 방식 상세**

  2.1 OAuth2 (카카오 로그인)

  목적: 사용자 신원 확인 및 초기 인증사용 시점: 최초 로그인 시에만
  application-prod.yml spring 참고
 

  주요 컴포넌트

  1. CustomOAuth2UserService (CustomOAuth2UserService.java)
    - 카카오에서 받은 사용자 정보 처리
    - 신규 사용자 생성 또는 기존 사용자 업데이트
  2. OAuth2AuthenticationSuccessHandler (OAuth2AuthenticationSuccessHandler.java)
    - OAuth2 인증 성공 후 JWT 토큰 생성
    - 프론트엔드로 토큰과 함께 리다이렉트

**3. 토큰 만료 시간**
- accessToken : 30분
- refreshToken : 1주일