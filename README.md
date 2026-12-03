## EconomicTermAssistant_Backend

경제·금융 용어를 검색하고, 용어와 관련된 최신 뉴스를 함께 볼 수 있는 경제 용어 사전 서비스의 백엔드입니다.

- 기간: 2023.12.20 ~ 2024.04.23
- 인원: 2인 팀 프로젝트 (백엔드 전담)
- 이후 고도화: [econ-pulse](https://github.com/hs98012/econ-pulse) (2026)

### 기술 스택

| 영역 | 기술 |
| --- | --- |
| Language | Java 17 |
| Framework | Spring Boot, Spring Data JPA |
| Database | MySQL (AWS RDS) |
| 외부 API | 네이버 뉴스 검색 API, NewsAPI |
| API 문서 | springdoc-openapi (Swagger UI) |
| Infra | Docker, GitHub Actions, AWS EC2 |

### API

| Method | URL | 설명 |
| --- | --- | --- |
| GET | `/economicWord` | 전체 용어 조회 |
| GET | `/economicWord/{economicWordId}` | 용어 상세 조회 |
| GET | `/economicWord/list/{economicPrefix}` | 입력한 글자로 시작하는 용어 검색 |
| GET | `/naverNews/{keyword}` | 키워드 관련 네이버 뉴스 검색 |
| GET | `/naverNews/image/{keyword}` | 키워드 관련 뉴스 이미지 URL 목록 |
| GET | `/news/{keyword}` | NewsAPI로 키워드 관련 뉴스 조회 |
| POST | `/bookmark` | 북마크 추가 |
| GET | `/bookmark/{uuid}` | 사용자(UUID)별 북마크 조회 |
| POST | `/bookmark/delete` | 북마크 삭제 |

실행 후 `/swagger-ui/index.html`에서 API 문서를 확인할 수 있습니다.

### 배포

`dev` 브랜치에 push하면 GitHub Actions가 다음 순서로 배포합니다.

1. Gradle 빌드
2. Docker 이미지 빌드 후 Docker Hub에 푸시
3. EC2에 SSH로 접속해 새 이미지로 컨테이너 실행

현재 AWS 리소스는 삭제되어 서비스는 운영하지 않습니다.
