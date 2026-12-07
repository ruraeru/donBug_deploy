# CLAUDE.md — donBug_Deploy

돈벌래 배포 레포. FE(Flutter, `donBug_FE`)와 BE(Spring Boot, `donBug_BE`)를 submodule 로 묶어 Docker 로 `https://donbug.ruraeru.xyz` 에 배포한다. 배포·운영 방법은 README.md. 각 하위 레포의 코드 규칙은 그 레포의 CLAUDE.md.

## 레포와 브랜치

| 레포 | 원격 | 작업 브랜치 | 배포 브랜치 |
|---|---|---|---|
| 이 레포 | github.com/ruraeru/donBug_deploy (공개) | `main`·`develop` 에 직접 커밋·push | — |
| FE | github.com/ruraeru/donBug | 기능 브랜치 → `develop` PR → `main` PR | `deploy` |
| BE | github.com/halo518/MoneyBug (다른 계정, push·머지 권한 있음) | 기능 브랜치 → `develop` PR → `main` PR | `deploy` |

- 남기는 브랜치는 FE·BE `develop`·`main`·`deploy`, 이 레포 `main`·`develop` 뿐이다. 기능 브랜치는 머지 뒤 지운다(`gh pr merge --merge --delete-branch`).
- 이 레포 `main` 은 `.gitmodules` 가 `branch = deploy`(운영), `develop` 은 `branch = develop`(테스트 배포). 둘은 서로 머지하지 않는다. 설정·문서는 `main` 에 커밋하고 `develop` 에 cherry-pick.
- 테스트 배포 = FE·BE `develop` 머지 → 이 레포 `develop` 에서 `git submodule update --remote` → 포인터 커밋·push → 서버 `git checkout develop && git pull && git submodule sync && git submodule update --init && ./deploy.sh`.
- 운영 배포 = FE·BE PR `develop → main` → `main → deploy` → 이 레포 `main` 포인터 커밋·push → 서버에서 `main` 으로 같은 명령.
- PR 은 merge commit 으로 머지. 커밋·PR 끝에 Claude attribution 을 붙인다.
- 배포 서버는 이 작업 환경과 **다른 호스트**(`ruraeru@docker:~/donBug_deploy`). 이 환경에서는 docker 명령 권한이 없고 운영 DB 에도 접근할 수 없다. 서버 작업은 사용자가 직접 실행하도록 명령을 준다(파일이 필요하면 이 레포에 커밋·push 해서 `git pull` 로 받게 한다).
- 자동 모드 분류기가 사용자 명시 없이 하는 PR 생성·머지·push 를 막을 수 있다. 사용자가 "PR 올리고 머지한 다음 배포 레포 포인터 올려줘" 라고 하면 그대로 진행한다.

## 구성

- `docker-compose.yml`: `web`(Caddy, `${WEB_PORT:-3004}:80`), `be`(`be.Dockerfile`, 환경변수로 설정), `db`(mysql:8.4, 테이블 `utf8mb4_unicode_ci`). 볼륨 `db_data`, `uploads`.
- `Caddyfile`: `/api/*` → `be:8080`, 나머지는 Flutter 웹(`try_files {path} /index.html`).
- `web.Dockerfile`: flutter git 태그(3.47.9)를 clone 해 Docker 안에서 `flutter build web --release`. 서버 모드가 기본이라 플래그 없음.
- `be.Dockerfile`: temurin 17, `application-secret.sample.yml` 을 secret 파일로 복사, `bootJar -x test`.
- `scripts/seed-test-staff.sql`: 근무표 테스트 직원 8명(kakao_id `test-staff-*`). `SET NAMES utf8mb4 COLLATE utf8mb4_unicode_ci` 필수.
- `scripts/seed-shop.sql`: 매장 코드를 받아 영업시간·파트 + 매니저 1명·알바 12명(`shop-staff-*`, 이름은 `이름(파트)` 형식). 다시 실행하면 이름을 덮어쓴다.
- `scripts/seed-annes.sql`: 앤티앤스(기본 코드 `GXM4-RKNQ`). 직원 파트 4개(오픈 평일·주말 오픈·미들·마감) + 알바 파트 4개, 직원 5명·알바 3명(`annes-*`). 직원 파트 컬럼이 있는 BE 가 뜬 뒤 실행.
- `docs/qa/2026-11-17/`: 전체 flow QA 기록(발견 170건, 보고서 25개).

## 지금까지 한 일 (2026-11 기준)

1. **BE 를 FE 계약에 맞춤**: FE `models.dart` JSON 이 계약(BE 가 맞춘다). id 는 문자열(`FeIdJsonModule`), enum 은 Dart `.name`(`EnumJson`), DTO 키는 `@JsonProperty`. `GET /api/v1/me/state` 가 FE `AppState` 모양 그대로 돌려준다(현재 `v: 4`). CORS.
2. **배포**: 이 레포, Caddy + BE + MySQL, 포트 3004.
3. **FE↔BE 연결**: `ApiClient`(토큰·refresh), `AppStore` 는 액션 후 `_remote` → `/me/state` reload. 웹 `WebBoot`(카카오 리다이렉트 로그인 → 매장 만들기 → 대시보드).
4. **모바일 서버 모드**: 앱 카카오 로그인은 `flutter_web_auth_2` 로 서버 OAuth → `donbug://auth` 로 토큰. `MobileBoot`/`enterApp` 이 상태로 첫 화면 결정.
5. **데모 제거·실제 연동**: 서버 모드가 기본(`--dart-define=DEMO=true` 면 데모). QR 출근(30초 회전 HMAC 토큰, 웹 POS 표시 + 앱 카메라 스캔, 출근 시 필수), 보건증 사진·서명 이미지 업로드, AI 노무 도우미(근무표와 같은 Ollama 서버 `LLM_*`, 매장 데이터 맥락·노무 점검·알바생 사용).
6. **테스트 계정**: `TEST_LOGIN_TOKEN`(비밀, 16자+) → 로그인 화면 로고 길게 누르기(앱·웹). 운영에서 공개 우회 `test_token` 은 끔.
7. **웹 모바일 화면**: 폭 700 미만이면 웹에서도 모바일 앱 화면, 알바생은 웹에서 항상 모바일 화면. 사장님은 "모바일 화면 / PC 화면으로" 전환. 빈 곳 탭하면 키보드 내림.
8. **근무표 개편 (autoSchedule_FE 이식)**: 매장 설정(영업시간·사업장 규모·파트 CRUD), 직원 고정 파트·요일별 근무시간, 월 근무표(작성 중/확정·출처), 편집기 초안 모드(되돌리기·저장), 이름 있는 주간 템플릿, AI 근무표 생성(Ollama `ai.ruraeru.xyz` qwen, 백그라운드 job, 알바는 고정 파트·직원만 AI). 레퍼런스: github.com/ruraeru/autoSchedule_FE.
9. **실시간 반영**: `GET /api/v1/me/changes?since=` 롱 폴링(매장 쓰기 요청·가입 신청·AI 생성 완료가 신호), 60초 주기 확인, 탭 화면 당겨서 새로고침, 앱 버전이 다르면 업데이트 안내.
10. **대시보드 근무표**: 오늘 타임라인(TodayStrip) · 월 통계 · 직원 주간 근무 현황.
11. **QA 수정 (2026-11-17 QA, 170건)**: 기본 격리 READ_COMMITTED + 매장 행 먼저 잠금, 상태 전환 행 잠금, 롱 폴링이 DB 연결을 잡지 않게(`DB_POOL_SIZE` 기본 20), 오류 응답 `{code,message,details}` 통일(무결성·잠금 실패 409 `CONFLICT`), 작성 중인 달 근무 노출 규칙 통일. 남긴 것: 재직 인원이 바뀌면 지난 달 가산수당이 소급됨(월별 규모 이력 필요), 같은 이름 템플릿 허용.
12. **프로필·매장 정보**: 본인 프로필 수정(이름·연락처·사진, `PATCH /me/profile`, `/me/photo`, `GET /people/{id}/photo`). 이름을 바꾸면 `name`·`fullName` 둘 다 바뀐다. 연락처는 본인과 그 매장 사장님만 본다. 모바일 매장 정보 수정(이름·주소·영업시간), 모바일 뒤로가기 누르는 영역 48×58.
13. **직원 근무 파트**: 파트에 `flex`(직원 파트)·`days`(매일/평일/주말·공휴일). 자동 생성은 직원 파트를 먼저 고정 근무 없는 직원으로만 채우고(그 달 그 파트를 덜 맡은 사람 → 주 근로시간), 파트 이름으로 저장하며 영업시간으로 자르지 않는다. 알바 파트 빈칸은 그 뒤에 남는 직원이 "직원" 근무로 메운다. 직원 고정 근무는 요일마다 직원 파트 하나 또는 시간(`fixedParts`·`workHours`), 하루라도 고정이 있으면 순환에서 빠진다. PC 매장 설정에 "직원 근무 파트" 표, 직원 상세에 "고정 근무" 체크.
14. **알바생 휴무·대타**: 근무표 탭 "휴무 · 대타" 버튼은 현황("내 요청")을 먼저 열고 그 아래 버튼으로 신청. 홈에 내 요청 카드(상태·지원자).
15. **근무표 긴 이름**: 이름을 한 줄 말줄임 대신 줄바꿈(인원별·한 달·파트별·일간, 생성 미리보기). 대시보드 오늘 타임라인 막대만 말줄임 + 툴팁.
16. **아이콘·이름**: Android·iOS·웹 아이콘을 `assets/images/app_icon.svg` 로 교체(생성기 `test/app_icons_test.dart`, `GEN_ICONS=1`). 런처·웹 이름 `돈벌래`. Android adaptive icon 은 없다.
17. **AI 노무 도우미 개편**: Anthropic 을 걷어내고 근무표와 같은 Ollama 서버(`LLM_*`, `LlmClient`). 사장님 질문에는 직원별 유형·시급·공제·근무시간·계약서·보건증을 맥락으로 넘긴다(이름은 `직원1` 별칭으로 보내고 답에서 되돌림). 알바생도 쓸 수 있고 본인 데이터만 넘어간다. 답변에 근거 조항 칩. 매장 노무 점검(`POST …/ai/labor-audit`): 규칙 15개로 찾고 LLM 은 요약·조치만 쓰며, LLM 이 죽어도 규칙 결과는 나온다. 진입: PC 사이드바, 사장님 앱 홈·서류 탭, 알바생 MY.
18. **이메일 가입·로그인**: 카카오와 별도 계정. `POST /api/auth/email/{code,signup,login,password}`(`EmailAuthService`). 가입·비밀번호 재설정은 메일로 받은 6자리 코드(10분, 5번 틀리면 폐기, 60초 재발송 간격·시간당 5회)를 확인한다. 로그인 실패 10회면 그 이메일은 15분 잠금. 재설정하면 모든 기기 로그아웃. 이메일 가입자는 `users.kakao_id = "email:<소문자 이메일>"`, 비밀번호는 `users.password_hash`(bcrypt). FE 는 `EmailAuthScreen`(앱·웹 공용), 로그인 화면 "이메일로 시작하기 / 이메일로 로그인".
19. **회원가입 비밀번호 확인칸, 사장님 앱 출근 QR**: 사장님 앱 홈 "출근 QR" 줄이 웹 POS 와 같은 QR 화면을 연다(폰 폭에 맞춰 줄임).
20. **QR 토큰 한 번만 쓰기**: 토큰은 출근 한 번에만 쓰이고(다시 쓰면 409 `QR_USED`), 유효 시간은 자기 30초 + 5초. 쓰이면 서버가 다음 토큰을 주고 POS 는 상태 변경 신호(롱 폴링·10초 reload)마다 QR 을 다시 받는다.
21. **인건비 PDF 내보내기·정산 확정**: 웹 인건비 화면에서 그 달 직원별 급여를 PDF 로 저장(`pdf` 패키지, PDF 전용 폰트 `NotoSansKR-Regular.ttf` 6.2MB). 정산 확정은 끝난 달만, 서버 계산 값을 `payroll` 행으로 고정하고 `payroll_settlement`(매장·월 유니크)에 확정 시각. `POST`·`DELETE /stores/{id}/payroll-settlements/{yyyy-MM}`. `/me/state` 매장에 선택 키 `settlements`(`v` 는 4 그대로).

## 겪은 문제와 교훈

- **BE 가 시작 못 하면 `/api` 전체 502** (웹은 뜨고 로그인 창이 흰 화면). 단위 테스트는 컨텍스트를 안 띄워 못 잡는다. BE 변경 뒤에는 더미 DB 로 jar 를 띄워 `Started MoneyBugApplication` 을 확인한다:
  ```sh
  bash ./gradlew bootJar -x test -q && JWT_SECRET=0123456789012345678901234567890123456789 timeout 60 java -jar build/libs/MoneyBug-0.0.1-SNAPSHOT.jar --spring.config.additional-location=file:src/main/resources/application-secret.sample.yml --server.port=18099 --spring.datasource.url='jdbc:mysql://127.0.0.1:1/x' --spring.datasource.username=x --spring.datasource.password=x --spring.sql.init.mode=never --spring.jpa.hibernate.ddl-auto=none --spring.jpa.properties.hibernate.boot.allow_jdbc_metadata_access=false --spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect --spring.datasource.hikari.initialization-fail-timeout=-1 2>&1 | grep -E "Started |APPLICATION FAILED|Caused by"
  ```
- Spring Boot 4: `RestClient.Builder` 빈이 없다(`RestClient.builder()` 직접). 생성자가 둘인 빈은 주 생성자에 `@Autowired`. Jackson 3 (`tools.jackson.*`). 롱 폴링(`DeferredResult`)은 보안에서 `DispatcherType.ASYNC` 허용 필요.
- 근무표 월 저장(`PUT /schedules/{month}/shifts`)은 그 달 근무 전체를 보낸다. 퇴사자의 지난 근무도 포함되므로 BE 가 받아야 한다. 출근 기록 있는 근무는 삭제·변경하지 않고 `skipped`.
- FE `reload` 는 늦게 온 응답·편집 중 응답을 버린다(초안 덮어쓰기 방지).
- `/me/state` 의 `v` 를 올리면 예전 앱은 상태를 못 읽는다(업데이트 안내만). FE `AppState.version` 과 BE `FE_STATE_VERSION` 을 같이 바꾼다.
- 매장 코드는 8자 `XXXX-XXXX`(앱 입력칸 8칸).
- mysql 클라이언트 기본 latin1 → 한글 깨짐. `--default-character-set=utf8mb4` + `COLLATE utf8mb4_unicode_ci`.
- 웹 http 클라이언트는 스트리밍을 버퍼링해서 SSE 대신 롱 폴링을 쓴다.
- 새 컬럼은 `ddl-auto=update` 가 만든다(nullable 만). 최근 추가: `users.photo_url`, `store_part.flex`, `store_part.days`. 시드 SQL 이 새 컬럼을 쓰면 그 BE 가 한 번 뜬 뒤에 실행한다.
- 자동 생성은 알바 파트를 영업시간으로 자르고, 겹치는 알바 파트 부족을 합쳐 10시간 이하면 한 근무로 묶는다. 직원이 영업 전후에 일하거나 미들·마감처럼 겹치는 근무는 직원 파트로 만든다.
- 직원 파트 순환의 파트별 횟수 차이는 보통 1, 달에 따라 2 까지 벌어진다(날짜순으로 채우는 방식). 직원 고정 근무는 주 40시간·주 6일 한도를 검사하지 않고, 고정 파트는 파트의 적용 요일을 보지 않는다.
- LLM 서버(`ai.ruraeru.xyz`)는 `LLM_API_KEY` 없이는 401. 키가 비면 노무 도우미 질문은 502 `AI_FAILED`, 점검은 규칙 결과만 나온다. 노무 질문의 읽기 제한은 180초.
- 이메일 인증 코드와 로그인 실패 횟수는 BE 메모리에 있다. BE 를 재시작하면 발급된 코드가 사라지고, BE 를 여러 개 띄우면 맞지 않는다. `MAIL_HOST` 가 비면 코드 요청은 503 `MAIL_NOT_CONFIGURED`(`DEV_LOGIN_ENABLED=true` 면 코드를 BE 로그에 `[DEV MAIL]` 로 찍는다, 로컬 검증용).
- QR 사용 기록은 BE 메모리에 있다. 재시작 직전에 쓴 토큰은 남은 수명(최대 35초) 동안 한 번 더 통한다. 예전 POS 화면(앱 빌드)은 쓰인 QR 을 바로 바꾸지 않아 다음 직원이 최대 30초 동안 `QR_USED` 를 받는다.
- `pdf` 패키지는 TrueType(glyf) 폰트만 넣을 수 있다. 번들된 Noto Sans KR OTF(CFF)는 글자가 안 나와 TTF 를 따로 넣었다.
- 정산 확정은 화면이 먼저 바뀌고 서버에 보낸다. 서버가 거절하면 오류 토스트 뒤 원래대로 돌아간다. 확정한 달도 직원 이름·유형과 상세 창의 근무 기록 목록은 지금 데이터다.
- 웹 아이콘을 바꿔도 브라우저가 파비콘을 따로 저장해 예전 것이 남는다(사파리는 `~/Library/Safari/Favicon Cache`). 서버 확인은 `curl -s localhost:3004/favicon.png | wc -c`.
- 포인터를 머지 전 기능 브랜치 커밋에 걸어 두면 그 브랜치를 지우는 순간 서버가 받지 못한다. FE·BE `develop` 머지 뒤에 올린다.
- 로컬 검증 도구는 `.qa-wt/`(untracked): `harness/bin/stack up --fresh <jar>`(MySQL 컨테이너 + BE), `verify/*.sh`(QA 재현 37개, `50-profile.sh`, `60-ai-labor.sh` + `bin/fake-llm.py`, `QA_LLM_URL`, `70-email-auth.sh`, `71-qr-single-use.sh`, `72-payroll-settle.sh`), `bin/gw`·`bin/fl`(gradle·flutter 래퍼). 이 개발 머신에서는 docker 가 된다.

## 아직 안 된 것

- 휴대폰 푸시 알림(FCM/APNs) 없음.
- 이메일 계정: 실제 SMTP 로 메일을 보내 본 적이 없다(로컬은 로그로 확인). 카카오 계정과 연결, 로그인한 상태의 비밀번호 변경, 이메일 변경, 회원 탈퇴는 없다.
- QR 출근에 위치 확인 없음.
- 출근 기록 있는 근무 삭제 시도는 웹 근무 창에서 안내 없이 무시된다.
- 공휴일은 2026~2027년만.
- 실제 LLM(qwen) 으로 노무 도우미 답변 품질·JSON 형식·응답 시간을 확인한 적이 없다(로컬은 가짜 LLM 으로만 검증).
- AI 노무 도우미는 대화 이어가기·기록 저장이 없다(질문마다 단발).
- 모바일에는 파트 편집이 없고, 모바일 근무 추가 화면은 직원·알바 파트를 구분하지 않는다.
- 최근 화면 변경은 테스트와 스크린샷으로만 확인했다. 실제 기기·브라우저(Android·iOS 빌드 포함)에서 본 적이 없다.
