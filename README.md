# ⚙️ Travel App (Backend API Engine)

<div align="center">

**트리플(Triple) 스타일 맞춤형 여행 앱의 핵심 REST API 서버**
실시간 스카이스캐너 항공권 연동, Gemini AI 맞춤 코스 생성, 인터랙티브 플래너 시퀀스 관리,Stateless JWT 보안 인증

  <p align="center">
    <img src="https://img.shields.io/badge/Language-Java%2017-ED8B00?logo=openjdk&logoColor=white" alt="Java 17" />
    <img src="https://img.shields.io/badge/Framework-Spring%20Boot%203.5.0-6DB33F?logo=springboot&logoColor=white" alt="Spring Boot 3.5" />
    <img src="https://img.shields.io/badge/ORM-Spring%20Data%20JPA-6DB33F?logo=hibernate&logoColor=white" alt="Spring Data JPA" />
    <img src="https://img.shields.io/badge/Database-MariaDB-003545?logo=mariadb&logoColor=white" alt="MariaDB" />
    <img src="https://img.shields.io/badge/Security-Spring%20Security%20%7C%20JWT-000000?logo=jsonwebtokens&logoColor=white" alt="JWT" />
    <img src="https://img.shields.io/badge/Build-Gradle-02303A?logo=gradle&logoColor=white" alt="Gradle" />
  </p>

🔗 **[📱 프론트엔드 레포지토리 바로가기 (travel_app_front)](https://github.com/junha2020/travel_app_front)**

  </div>

---

## 🇯🇵 日本語サマリー (Project Summary in Japanese)

**Travel App（バックエンド API サーバー）** は、日本旅行プランナーサービスの REST API バックエンドです。Java 17・Spring Boot 3.5・Spring Data JPA・MariaDB を基盤とし、Skyscanner 航空券検索、Google Places 実データ自動シード、Gemini AI による旅行ルート自動生成機能を実装しました。

情報セキュリティ専攻の知見を活かし、単なる機能開発にとどまらず **OWASP API Security Top 10** に基づく脆弱性対策を徹底しています。

- **認証・認可の分離（BOLA 対策）**：Spring Security + Stateless JWT（JJWT）により公開 API と認証必須 API を明確に分離し、`@AuthenticationPrincipal` を用いてサービス層でデータ所有者の一致を検証（不正アクセス時は `401` / `403` を返却）しています。
- **外部 API キーの秘匿と安定性確保**：Google Places 写真取得用のバックエンドプロキシ（`/api/places/photo`）と正規表現ホワイトリスト検証を導入し、API キーを URL クエリではなく HTTP ヘッダ（`X-Goog-Api-Key`）で送信することでクライアントおよびログへの漏洩を防止しました。また、`RestTemplate` に Connect/Read タイムアウトを設定し、外部障害によるスレッド枯渇を防いでいます。
- **トランザクション整合性とテスト検証**：DDL による暗黙的コミット（`ALTER TABLE`）を排除してトランザクションのロールバック保証を維持し、MockMvc 統合テストによって BOLA 遮断・パストラバーサル防止・パスワード変更の動作を自動検証しています。

---

## 📌 1. 프로젝트 개요 (Overview)

- **레포지토리**: `travel_app` (Backend)
- **개발 인원**: 1인 개발 (김준하)
- **개발 기간**: 2025.06.18 ~ 2026.09.30
- **핵심 역할**:
  - **스카이스캐너 RapidAPI 연동**: 한-일 왕복 항공권 실시간 조회 및 좌석/탑승객 데이터 정규화
  - **Google Places(New) 실데이터 시딩 & 사진 프록시**: 4대 도시(도쿄·오사카·후쿠오카·삿포로) 명소·맛집 실데이터 자동 적재 및 API 키 은닉 프록시 제공
  - **Google Gemini AI 여행 코스 생성**: 도시·일수·테마 기반 맞춤형 일정 자동 생성 및 DB 장소 매핑
  - **인터랙티브 플래너 API**: 일정 CRUD, 드래그 앤 드롭 순서·일차 일괄 재정렬, 배낭(찜) 일괄 추가 및 추천 일정 복제
  - **시큐어 백엔드 아키텍처**: Stateless JWT 인증, OWASP BOLA(IDOR) 소유권 검증, 표준화된 예외 처리 및 보안 통합 테스트 구축

---

## 🛡️ 2. 보안 및 아키텍처 설계 (Security-First Architecture)

사이버보안 전공 지식을 바탕으로 단순 기능 구현을 넘어 **OWASP API Security Top 10** 기준의 취약점을 점검·보완했습니다.

1. **자격 증명 파일 완전 격리 (`application-secret.properties`)**
   - RapidAPI Key, Google Places/Gemini API Key, DB 접속 정보, JWT Secret Key를 `application-secret.properties`로 분리하고 `.gitignore`에 등록해 Git 커밋 이력 노출을 차단했습니다.

2. **Stateless JWT 인증 및 401/403 상태 코드 분리 (`SecurityConfig`, `JwtAuthenticationFilter`)**
   - `SessionCreationPolicy.STATELESS` 무상태 세션과 JJWT(`0.12.3`) HMAC-SHA 서명 기반 토큰 인증을 적용했습니다.
   - 공개 조회/인증 경로(`permitAll`)와 유료/개인화 경로(`authenticated`)를 엄격히 분리하고, `AuthenticationEntryPoint`를 통해 무토큰·만료 요청 시 `401 Unauthorized` JSON 응답을 반환합니다.
   - `WebMvcConfig`의 CORS 허용 Origin을 `@Value("${app.cors.allowed-origins:...}")`로 외부화해 배포 환경 유연성을 확보했습니다.

3. **OWASP API1:2023 BOLA(IDOR) 소유권 검증 (`PlanService`, `UserService`)**
   - 컨트롤러에서 `@AuthenticationPrincipal UserDetails`로 JWT 인증 주체(`username`)를 직접 추출하고, 클라이언트가 보낸 `userId` 파라미터는 신뢰하지 않습니다.
   - **`Plan` 도메인**: `validatePlanOwnership()` 헬퍼에서 토큰의 `username`으로 조회한 `currentUser.getId()`와 `plan.getUserId()`를 대조하며, 일정 생성·복제·AI 일정 생성 시에도 토큰 주인의 ID를 강제 주입합니다. (비공개 일정 타인 조회·수정·삭제 시 `403 Forbidden`)
   - **`User` 도메인**: 회원 정보 조회(`/api/users/me`) 및 수정(`PUT /api/users/{userId}`) 시 대상 유저의 `userName`과 토큰 주체를 대조해 타인 접근을 `403 Forbidden`으로 차단합니다.

4. **외부 API 키 은닉 및 입력값 검증 (`GooglePlacesService`, `GeminiService`)**
   - **사진 프록시 (`/api/places/photo`)**: DB와 응답에 Google API 키가 노출되지 않도록 `/api/places/photo?name=...` 프록시 경로를 저장하고, 서버가 `X-Goog-Api-Key` 헤더로 이미지를 대신 조회합니다.
   - **정규식 화이트리스트 검증**: `^places/[A-Za-z0-9_-]+/photos/[A-Za-z0-9_-]+$` 정규식으로 악성 경로 조작(`../`, `?`, `&` 등)을 차단합니다.
   - **유료 API 접근 제어 & 입력 제한**: `/api/places/search/google`을 인증 필수로 잠그고, Gemini AI 일정 생성 시 `days` 범위를 `1~10`일로 제한해 과도한 쿼터 소모와 비정상 날짜 생성을 방지합니다.

5. **비밀번호 보안 (`BCrypt`, CWE-640 방어)**
   - `BCryptPasswordEncoder`로 비밀번호를 단방향 해싱(자동 Salt + Key Stretching)해 저장합니다.
   - 비밀번호 재설정 응답 DTO(`ResetPasswordResponseDTO`)에서 임시 비밀번호 평문 필드를 제거(CWE-640 방어)하고, 마이페이지 비밀번호 변경 시 `passwordEncoder.matches()`로 현재 비밀번호를 검증한 뒤 최소 8자 정책(`@Size(min = 8, max = 20)`)으로 갱신합니다.

---

## 🔧 3. 주요 트러블슈팅 및 설계 의사결정

| 이슈 / 리스크                             | 원인 분석                                                                                                             | 해결 방안 및 효과                                                                                                                  |
| :---------------------------------------- | :-------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------- |
| **`Plan.updatedAt` 미갱신 버그**          | `updatedAt` 필드에 `@CreationTimestamp`가 잘못 부착되어 수정 시에도 최초 생성 시각으로 고정됨                         | `@UpdateTimestamp`로 교체해 JPA 더티 체킹 시 수정 시각 자동 갱신                                                                   |
| **일정 삭제 시 트랜잭션 롤백 파괴 위험**  | `PlanService.delete()` 내부의 `ALTER TABLE plan AUTO_INCREMENT = 1` DDL이 MariaDB 암묵적 커밋(Implicit Commit)을 유발 | 해당 DDL 및 미사용 `EntityManager` 제거로 트랜잭션 원자성과 테스트 격리 보장                                                       |
| **외부 API 지연에 따른 장애 전파 위험**   | 기본 `new RestTemplate()`은 Connect/Read 타임아웃이 무한대여서 외부 장애 시 서버 스레드 고갈 우려                     | `RestTemplateConfig`에서 `SimpleClientHttpRequestFactory` 기반 Connect `5초` · Read `30초` 타임아웃 Bean 주입                      |
| **예외 스택트레이스 노출 및 응답 불일치** | `e.printStackTrace()`와 문자열 응답으로 인해 내부 오류 노출 및 프론트(`data.message`) 파싱 불일치 발생                | `GlobalExceptionHandler`에서 `@Slf4j log.error`로 은닉하고, `400/403/500` 모두 `{"message": ...}` JSON 응답으로 통일               |
| **목업 장소 데이터 한계**                 | 초기 `data.sql`이 고정 Unsplash 이미지와 임의 평점을 사용해 실제 여행지 정보와 괴리 발생                              | `DataInitializer`가 DB 공백 시 `GooglePlacesService`로 실데이터(`editorialSummary`, 실제 평점, 사진 프록시)를 자동 적재하도록 개편 |

---

## 🛠️ 4. 기술 스택 (Tech Stack)

| 구분              | 기술                            | 상세 스펙                                       |
| :---------------- | :------------------------------ | :---------------------------------------------- |
| **Language**      | Java                            | OpenJDK 17 (LTS)                                |
| **Framework**     | Spring Boot                     | 3.5.0                                           |
| **Build Tool**    | Gradle                          | Gradle Wrapper                                  |
| **Persistence**   | Spring Data JPA                 | Hibernate ORM                                   |
| **Database**      | MariaDB                         | MariaDB Java Client                             |
| **Security**      | Spring Security                 | 6.x & JJWT 0.12.3                               |
| **External APIs** | Google Places (New)             | 장소 검색 · `editorialSummary` · 사진 프록시    |
|                   | Google Gemini AI                | 실시간 맞춤 여행 코스 생성                      |
|                   | Skyscanner / Weather / Currency | 항공권 · 날씨 · 엔화 환율 연동                  |
| **Test**          | JUnit 5 & Spring MockMvc        | `@SpringBootTest`, `@Transactional` 통합 테스트 |

---

## 📊 5. 핵심 REST API 명세 요약

|            Method             | URI                                                | 설명                                                               |  인증  |
| :---------------------------: | :------------------------------------------------- | :----------------------------------------------------------------- | :----: |
|           **POST**            | `/api/users/register` · `/login`                   | 회원가입 및 JWT 토큰 발급                                          | 비인증 |
|           **POST**            | `/api/users/find-username` · `/reset-password`     | 아이디 찾기 및 비밀번호 재설정                                     | 비인증 |
|         **GET / PUT**         | `/api/users/me` · `/api/users/{userId}`            | 본인 회원 정보 조회 및 비밀번호/정보 수정 (BOLA 검증)              |  필수  |
|            **GET**            | `/api/places` · `/api/places/{placeId}`            | 장소 목록 페이징 및 상세 조회                                      | 비인증 |
|            **GET**            | `/api/places/photo`                                | Google Places 사진 프록시 조회 (정규식 검증)                       | 비인증 |
|            **GET**            | `/api/places/search/google`                        | 구글 실시간 장소 검색 및 DB 자동 캐싱                              |  필수  |
|            **GET**            | `/api/external/flights` · `/weather` · `/currency` | 실시간 항공권 · 도시 날씨 · 엔화 환율 조회                         | 비인증 |
| **POST / GET / PUT / DELETE** | `/api/plans/**`                                    | 여행 일정 생성·조회·수정·삭제·순서변경·벌크추가·복제 (소유권 검증) |  필수  |
|           **POST**            | `/api/plans/ai-generate`                           | Gemini AI 맞춤 코스 생성 (`days` 1~10일 검증)                      |  필수  |
|    **GET / POST / DELETE**    | `/api/backpack/**`                                 | 내 배낭(찜) 목록 조회·추가·해제                                    |  필수  |

---

## 🧪 6. 자동화 테스트 검증 (`./gradlew test`)

`UserControllerTest` 및 `ExternalApiControllerTest`를 통해 핵심 보안·기능 시나리오를 자동화 테스트로 검증했습니다. (`@Transactional` 적용으로 테스트 종료 시 DB 변경 자동 롤백)

| 테스트 케이스                             | 검증 내용                                                   |       기대 결과       |
| :---------------------------------------- | :---------------------------------------------------------- | :-------------------: |
| `testRegisterUser`                        | 신규 회원 가입 요청 처리                                    |     `201 Created`     |
| `testGetMe_BolaForbidden`                 | 타인의 JWT 토큰으로 `/api/users/me` 조회 시도               |    `403 Forbidden`    |
| `testDeletePlan_SecurityAndBola`          | 무토큰 삭제 → 타인 토큰 BOLA 삭제 → 본인 토큰 삭제 3단 검증 | `401` → `403` → `204` |
| `testPlacePhoto_InvalidPathBlocked`       | 사진 프록시에 악성 경로(`places/../../hack?key=evil`) 전달  |   `400 Bad Request`   |
| `testChangePassword_ValidationAndSuccess` | 현재 비밀번호 불일치 차단 및 일치 시 BCrypt 재암호화 변경   |   `400` → `200 OK`    |

---

## 🚀 7. 로컬 실행 가이드 (Getting Started)

### 요구사항 (Prerequisites)

- **Java**: JDK 17 이상
- **Database**: MariaDB 10.6 이상

### 실행 순서

1. 레포지토리 클론:

   ```bash
   git clone https://github.com/junha2020/travel_app.git
   cd travel_app
   ```

2. 시크릿 설정 파일 생성 (`src/main/resources/application-secret.properties`):

   ```properties
   spring.datasource.password=YOUR_DB_PASSWORD
   jwt.secret=YOUR_JWT_SECRET_KEY_AT_LEAST_32_CHARS
   gemini.api.key=YOUR_GEMINI_API_KEY
   google.places.api.key=YOUR_GOOGLE_PLACES_API_KEY
   rapidapi.skyscanner.key=YOUR_RAPIDAPI_KEY
   ```

3. 서버 실행 및 테스트 검증:

   ```bash
   ./gradlew clean bootRun
   ./gradlew test
   ```

   - 서버는 기본 `http://localhost:8080` 포트에서 실행됩니다.

---
