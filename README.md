# weatherTraffic — 경로별 날씨·옷차림·교통 혼잡도 안내 서비스

자차로 이동하는 사람이 출발지·경유지·도착지를 입력하면, **경로가 지나가는 지역마다**
도착 예상 시각의 기온·날씨, 체감온도 기반 옷차림, 도로 혼잡도를 보여주는 웹 서비스입니다.

| 구분 | 내용 |
|---|---|
| 개발 환경 | Eclipse 2026-06 · JDK 25 · Tomcat 11 · MySQL 8.0 · Maven |
| 사용 기술 | Servlet, JSP, JSTL(core·fmt·xml·sql), EL, Action Tag, JDBC, Gson, Bootstrap 5, Chart.js |
| Open API | 카카오 로컬(장소 검색·좌표→행정구역), 카카오모빌리티 자동차 길찾기, 기상청 단기예보 |

---

## 1. 실행 방법

### ① DB 만들기
MySQL Workbench에서 `sql/schema.sql` 파일을 열고 전체 실행(번개 아이콘)합니다.
`weatherTraffic` 데이터베이스와 테이블 5개가 만들어집니다.

### ② 설정 파일 입력
`src/main/resources/config.properties` 를 열고 값을 넣습니다.
```properties
DB_USER=root
DB_PASSWORD=MySQL 비밀번호
KAKAO_REST_API_KEY=카카오디벨로퍼스 [앱 키] > REST API 키
KMA_SERVICE_KEY=공공데이터포털 [마이페이지] > 일반 인증키
```
> ⚠️ 과제 제출·공유 전에는 키와 비밀번호를 지우세요.

### ③ Eclipse로 가져오기
1. **File → Import → Maven → Existing Maven Projects** → 이 폴더 선택 → Finish
2. 처음에는 라이브러리를 내려받느라 시간이 걸립니다 (오른쪽 아래 진행률).
3. 빨간 오류가 남아 있으면 프로젝트 우클릭 → **Maven → Update Project** (Force Update 체크)

### ④ Tomcat 11로 실행
1. Servers 탭에서 Tomcat 11 서버 우클릭 → **Add and Remove** → `weatherTraffic` 추가
2. 서버 Start → 브라우저에서 `http://localhost:8080/weatherTraffic/` 접속

### ⑤ 확인 순서
메인에서 `서울역` → `부산역` 검색 → 요약 페이지 → 지역 카드 클릭 → 상세 페이지 → 통계 페이지

---

## 2. 프로젝트 구조

```
weatherTraffic
├─ pom.xml                         Maven 의존성 (JSTL 3.0, MySQL, Gson)
├─ sql/schema.sql                  테이블 생성 SQL
└─ src/main
   ├─ resources/config.properties  API 키·DB 접속 정보
   ├─ java/com/weatherTraffic
   │  ├─ controller   Servlet (요청 받기 → DAO/Service 호출 → JSP로 forward)
   │  │   MainServlet /main · SearchServlet /search · SummaryServlet /summary
   │  │   DetailServlet /detail · HistoryServlet /history · StatsServlet /stats
   │  ├─ service      핵심 로직
   │  │   RouteService   경로 → 지역 추출 → 혼잡도 계산 → 저장
   │  │   WeatherService 날씨 수집 (이미 있으면 API 재호출 안 함)
   │  ├─ api          외부 API 호출 + JSON 파싱
   │  │   KakaoApiClient · KmaApiClient · ApiException
   │  ├─ dao          JDBC로 테이블 CRUD
   │  │   RegionDAO · WeatherDAO · SearchHistoryDAO · RouteRegionDAO · TrafficRoadDAO
   │  ├─ dto          테이블 한 행 / API 응답을 담는 객체
   │  ├─ listener     AppInitListener (JSTL sql 태그용 DataSource 등록)
   │  └─ util         ConfigUtil · DBUtil · GridConverter · HttpUtil · WeatherUtil · DateUtil
   └─ webapp
      ├─ index.jsp                 <jsp:forward> 로 /main 이동
      └─ WEB-INF
         ├─ web.xml                UTF-8 인코딩, 오류 페이지, fmt 로케일
         ├─ data/clothes.xml       체감온도별 옷차림 기준표 (JSTL xml 태그로 읽음)
         └─ views                  JSP (WEB-INF 안에 있어 Servlet을 거쳐야만 열림)
            ├─ common/header.jsp, footer.jsp
            ├─ main.jsp · summary.jsp · detail.jsp · history.jsp · stats.jsp · error.jsp
```

## 3. 동작 흐름

```
[main.jsp] 출발·경유·도착 입력
   │ POST /search
   ▼
SearchServlet ─► RouteService
   1. KakaoApiClient.searchPlace()   "서울역" → 좌표          (카카오 로컬)
   2. KakaoApiClient.getRoute()      경로 + 도로별 교통상태     (카카오 길찾기)
   3. pickCheckpoints()              25km마다 경로 위 지점 선택
   4. KakaoApiClient.coordToRegion() 지점 → "충청남도 천안시"  (카카오 로컬)
   5. GridConverter.toGrid()         위경도 → 기상청 격자(nx, ny)
   6. WeatherService.ensureForecast() 격자별 예보 수집·저장     (기상청)
   7. calculateCongestion()          지역별 평균속도·혼잡률 계산
   8. DAO로 searchHistory / region / weather / routeRegion / trafficRoad 저장
   │ redirect /summary?searchId=N   (새로고침 시 중복 검색 방지: PRG 패턴)
   ▼
SummaryServlet ─► DAO 조회 ─► [summary.jsp] 지역별 카드
   │ 카드 클릭 /detail?id=N
   ▼
DetailServlet ─► DAO 조회 ─► [detail.jsp] 24시간 기온 그래프 · 옷차림 · 도로 혼잡도
```

## 4. 과제 요구사항 대응표

| 요구사항 | 구현 위치 |
|---|---|
| Maven 프로젝트 | `pom.xml` |
| 외부 Open API 데이터 수집 | `api/KakaoApiClient`, `api/KmaApiClient`, `util/HttpUtil` |
| JSON 파싱 및 객체 변환 | Gson `JsonParser` → `RouteDTO`, `WeatherDTO`, `RegionDTO`, `PlaceDTO` |
| JDBC + MySQL 저장 | `dao/*DAO`, `util/DBUtil`, `sql/schema.sql` |
| Table + DTO + DAO + Servlet + JSP | 테이블 5개 ↔ DTO ↔ DAO ↔ Servlet 6개 ↔ JSP |
| MVC (Servlet → JSP forward) | 모든 JSP를 `WEB-INF/views`에 두고 Servlet에서 `forward` |
| 검색 | 검색 기록 키워드 검색 (`SearchHistoryDAO.search`, LIKE) |
| 정렬 | 요약(경로순/추운 순/막히는 순), 기록(최신/거리/시간), 도로(거리/혼잡) |
| 필터링 | 통계의 날짜별 기온 조회 (`<sql:param>`), 혼잡률 NULL 제외 |
| 가공·분석 | 경로 → 지역 추출, 도착 예상 시각, 체감온도, 혼잡률, 일교차, 시간대별 혼잡도 |
| CRUD | 등록(검색 저장), 조회(요약·상세·기록), 수정(날씨 UPSERT), 삭제(기록 삭제) |
| **JSTL core** | `c:forEach`, `c:if`, `c:choose/when/otherwise`, `c:set`, `c:out`, `c:import`, `c:catch` |
| **JSTL fmt** | `fmt:formatDate`(도착 시각), `fmt:formatNumber`(거리·기온·통행료) |
| **JSTL xml** | `detail.jsp`: `x:parse`, `x:forEach`, `x:if`, `x:choose`, `x:out` 로 `clothes.xml` 처리 |
| **JSTL sql** | `stats.jsp`: `sql:query`, `sql:param` 으로 통계 4종 직접 조회 |
| **EL** | `${rr.weather.temperature}`, `${param.origin}`, `${applicationScope.dataSource}` 등 |
| **Action Tag** | `jsp:forward`(index.jsp), `jsp:include`+`jsp:param`(머리말·꼬리말), `jsp:useBean`(현재 시각) |
| Bootstrap | 전 페이지 (카드, 배지, 표, 폼, 네비게이션) |

## 5. 테이블 관계

```
searchHistory 1 ──< routeRegion >── 1 region
                        │
                        └──< trafficRoad
weather  (region 과 nx, ny 격자 좌표로 연결)
```
- 검색 기록을 삭제하면 `ON DELETE CASCADE` 로 routeRegion, trafficRoad 도 함께 삭제됩니다.
- weather 는 (nx, ny, fcstDateTime) UNIQUE 이므로 같은 격자는 여러 검색에서 공유하고, 새 예보가 오면 갱신(UPSERT)합니다.

## 6. 핵심 로직 설명 (보고서용)

**경로에서 지역 뽑기** (`RouteService.pickCheckpoints`)
카카오 길찾기는 경로를 수백~수천 개의 도로 구간으로 돌려줍니다. 모든 좌표를 지역으로 바꾸면
API 호출이 너무 많아지므로, 누적 거리가 `ROUTE_SAMPLE_KM`(기본 25km)를 넘을 때마다 한 지점만 고르고,
경유지·도착지 지점은 반드시 포함합니다. 같은 지역은 하나로 합칩니다.

**도착 예상 시각** — 출발 시각 + 그 지점까지 누적 소요시간(초). 이 시각과 가장 가까운 예보를 보여줍니다.

**혼잡률** = (정체·지체·사고 구간 거리) ÷ (교통정보가 있는 구간 거리) × 100
→ 10% 미만 원활 / 30% 미만 서행 / 50% 미만 지체 / 그 이상 정체 (이 서비스에서 정한 기준)

**체감온도** — 기상청 겨울철 체감온도 공식 (기온 10℃ 이하, 풍속 4.8km/h 이상일 때 적용)
`13.12 + 0.6215T − 11.37V^0.16 + 0.3965V^0.16·T` (V: km/h)

**격자 변환** (`GridConverter`) — 기상청 활용가이드의 람베르트 정각원추도법 변환식.
기상청 격자 엑셀의 서울 종로구 9개 행(예: 126.98, 37.57 → 60, 127)으로 결과가 일치함을 확인했습니다.

**API 호출 절약** — 같은 격자의 최신 발표 예보가 DB에 있으면 기상청 API를 다시 부르지 않습니다.

## 7. 자주 나는 오류

| 증상 | 해결 |
|---|---|
| `config.properties 의 ... 값을 입력하세요` | 설정 파일에 키·비밀번호 입력 |
| `Access denied for user 'root'` | `DB_PASSWORD` 확인 |
| `Unknown database 'weatherTraffic'` | `sql/schema.sql` 실행 |
| 카카오 `HTTP 401/403` | REST API 키 확인, 카카오디벨로퍼스 앱에서 [카카오맵] 사용 설정 ON |
| 기상청 `SERVICE_KEY_IS_NOT_REGISTERED_ERROR` | 활용신청 후 1~2시간 대기, 키 다시 복사 |
| 한글이 `???` 로 저장됨 | DB를 `schema.sql` 로 만들었는지 확인 (utf8mb4) |
| Windows에서 테이블 이름이 소문자로 보임 | MySQL 기본 설정(lower_case_table_names=1) 때문이며 동작에는 문제없음 |
