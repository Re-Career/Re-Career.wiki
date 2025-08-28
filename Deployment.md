## 배포 프로세스   
<img width="433" height="677" alt="image" src="https://github.com/user-attachments/assets/5bfa6226-27a1-4859-a213-8e29dd1a369c" />



## CI/CD 파이프라인 설명   
Re-Career 백엔드는 GitHub Actions를 사용하여 자동화된 CI/CD 파이프라인을 구성하고 있습니다.

  - 테스트 파이프라인: backend-test.yaml
  - 배포 파이프라인: backend-deploy.yaml



**1. 테스트 파이프라인 (CI)**

  트리거 조건
  - main 브랜치에 Push될 때
  - main 브랜치로 Pull Request가 생성될 때
  - backend/ 디렉토리에 변경사항이 있을 때만 실행

  실행 환경
  - OS: Ubuntu Latest
  - Java: OpenJDK 21 (Temurin 배포판)
  - 빌드 도구: Gradle

  실행 단계
  1. 소스 코드 체크아웃
  2. JDK 21 설정
  3. Gradle 캐시 설정 (빌드 성능 향상)
  4. 실행 권한 부여 (gradlew)
  5. 단위 테스트 실행 (./gradlew test)
  6. 프로젝트 빌드 (./gradlew build)
  7. 코드 스타일 검사 (./gradlew check)

**2. 배포 파이프라인 (CD)**

  트리거 조건
  - GitHub Release가 발행(published)될 때

  배포 방식
  - 플랫폼: Render
  - 배포 방식: Deploy Hook을 통한 자동 배포
  - Render Deploy Hook URL을 호출하여 배포 트리거

## 환경별 설정 (dev, prod)   
- backend/src/main/resources
- .env.example 파일 참고