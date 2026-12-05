## 백엔드 개발자

Spring Boot·Kubernetes 기반 멀티테넌시 서비스를 개발·운영하는 7년차 백엔드 개발자입니다.
과금 미터링 데이터 파이프라인을 설계해 일 수십만 건을 수집·집계하고,
서비스 개발과 운영을 함께 맡아 리소스·노드 안정화 같은 운영 이슈를 인프라와 함께 풀어왔습니다.

마주친 결정과 공부한 것을 블로그에 기록합니다.

### 기술 스택

**Backend**  
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white)

**Infra / DevOps**  
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white) ![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)

**Data**  
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**AI**  
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)

### 개인 프로젝트

백엔드 본업 외에 직접 만들고 운영하는 개인 프로젝트입니다.

- [claude-ops-agent](https://github.com/idean3885/claude-ops-agent) - 이슈 플로우·콘텐츠 작성·교차 검증을 묶은 개인 개발 운영 하네스
- [trip-planner](https://github.com/idean3885/trip-planner) - 자연어로 숙소·항공·활동을 검색해 여행 일정을 짜는 1인 풀스택 프로젝트
- [claude-slack-to-notion](https://github.com/idean3885/claude-slack-to-notion) - Slack 스레드 → Notion MCP 플러그인

#### 실험

궁금한 백엔드 동작을 직접 구성하고 재 보는 실험입니다.

모아 두는 곳 → [backend-experiments](https://github.com/backend-experiments)

- [kafka-log-consumer-lag-and-loss](https://github.com/backend-experiments/kafka-log-consumer-lag-and-loss) - Kafka 로그 소비가 밀릴 때 메모리가 어디서 오르는지, acks · 커밋 순서별 유실 · 중복을 재현
- [batch-chunk-recovery](https://github.com/backend-experiments/batch-chunk-recovery) - 배치가 실행 중에 죽거나 긴 범위를 복구할 때 청크 커밋 · 재시도 · 힙 피크를 재현
- [apisix-standalone-swap](https://github.com/backend-experiments/apisix-standalone-swap) - APISIX 뒤 앱 컨테이너를 교체할 때 진행 중 다운로드가 끊기지 않는 방식을 확인
- [apisix-standalone-rolling](https://github.com/backend-experiments/apisix-standalone-rolling) - APISIX standalone 단일 노드에서 배포 방식별로 롤링 배포 중 요청이 끊기는지 측정
- [grpc-vs-rest](https://github.com/backend-experiments/grpc-vs-rest) - 같은 도메인 코어에 gRPC 와 REST 를 붙여 속도를 비교
- [spring-read-write-splitting](https://github.com/backend-experiments/spring-read-write-splitting) - Spring · JPA 읽기 분리(조회는 레플리카) 구성과 효과
- [pinpoint-storage-outage](https://github.com/backend-experiments/pinpoint-storage-outage) - 핀포인트 서버 장애 때 에이전트를 붙인 앱에 커넥션 · 메모리가 쌓이는지 재현

### Blog

주요 글은 블로그에 정리합니다 → [blog.idean.me](https://blog.idean.me)
