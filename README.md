<div align="center">

![header](https://svg-banners.vercel.app/api?type=glitch&text1=Seunghyun&width=800&height=300)
</div>

## 정승현 | 백엔드 개발자

기능을 설계할 때 예외 케이스와 실패 시나리오부터 정의하는 백엔드 개발자입니다.

## Projects

### [outplanetton](https://github.com/Seunghyun-Jeong/outplanetton)

**사진과 글을 올리고 팔로우, 댓글, DM으로 소통하는 인스타그램형 SNS**

<img src="https://img.shields.io/badge/Java-000000?style=flat-square&logo=openjdk&logoColor=F89820"/> <img src="https://img.shields.io/badge/Spring%20Boot-000000?style=flat-square&logo=springboot&logoColor=6DB33F"/> <img src="https://img.shields.io/badge/JPA-000000?style=flat-square&logo=hibernate&logoColor=BCAE79"/> <img src="https://img.shields.io/badge/MySQL-000000?style=flat-square&logo=mysql&logoColor=4479A1"/> <img src="https://img.shields.io/badge/Kafka-000000?style=flat-square&logo=apachekafka&logoColor=white"/> <img src="https://img.shields.io/badge/Redis-000000?style=flat-square&logo=redis&logoColor=FF4438"/> <img src="https://img.shields.io/badge/Kubernetes-000000?style=flat-square&logo=kubernetes&logoColor=326CE5"/>

| 개선한 것 | 전 | 후 |
|:---|---:|---:|
| 게시글 100건 조회 쿼리 | 321회 | **5회** |
| 전체 피드 첫 페이지 조회(MySQL, 30만 건) | 284ms | **0.07ms** |
| 동시 재발급 요청 12건에 발급된 토큰 | 8개 | **1개** |

- 메인, 알림, DM 세 서비스로 나눈 MSA 구조
- Transactional Outbox와 멱등 컨슈머로 알림 유실과 중복 처리 방지

<br/>

### [with-won](https://github.com/Seunghyun-Jeong/with-won)

**보이스피싱 피해구제 심사 지원 서비스, 6인 팀의 팀장으로 AI와 백엔드 파트 담당**

<img src="https://img.shields.io/badge/Java-000000?style=flat-square&logo=openjdk&logoColor=F89820"/> <img src="https://img.shields.io/badge/Spring%20Boot-000000?style=flat-square&logo=springboot&logoColor=6DB33F"/> <img src="https://img.shields.io/badge/JPA-000000?style=flat-square&logo=hibernate&logoColor=BCAE79"/> <img src="https://img.shields.io/badge/MySQL-000000?style=flat-square&logo=mysql&logoColor=4479A1"/> <img src="https://img.shields.io/badge/Claude%20API-000000?style=flat-square&logo=claude&logoColor=D97757"/> <img src="https://img.shields.io/badge/CLOVA%20OCR-000000?style=flat-square&logo=naver&logoColor=03C75A"/>

| 구현한 것 | 내용 |
|:---|:---|
| 개인정보 보호 | 외부 LLM 호출 전 **마스킹과 가명 처리** |
| AI 결과 검증 | LLM이 낸 근거를 **원문과 코드로 대조** |
| AI 작업 큐 | OCR과 LLM 호출을 **DB 폴링 큐**로 처리, 일시적 실패는 재시도 |

<br/>

## Tech Stack

<img src="https://img.shields.io/badge/Java-000000?style=for-the-badge&logo=openjdk&logoColor=F89820"/> <img src="https://img.shields.io/badge/Spring%20Boot-000000?style=for-the-badge&logo=springboot&logoColor=6DB33F"/> <img src="https://img.shields.io/badge/Spring%20Security-000000?style=for-the-badge&logo=springsecurity&logoColor=6DB33F"/> <img src="https://img.shields.io/badge/JPA-000000?style=for-the-badge&logo=hibernate&logoColor=BCAE79"/> <img src="https://img.shields.io/badge/Node.js-000000?style=for-the-badge&logo=nodedotjs&logoColor=339933"/>

<img src="https://img.shields.io/badge/Kafka-000000?style=for-the-badge&logo=apachekafka&logoColor=white"/> <img src="https://img.shields.io/badge/MySQL-000000?style=for-the-badge&logo=mysql&logoColor=4479A1"/> <img src="https://img.shields.io/badge/Redis-000000?style=for-the-badge&logo=redis&logoColor=FF4438"/> <img src="https://img.shields.io/badge/MongoDB-000000?style=for-the-badge&logo=mongodb&logoColor=47A248"/>

<img src="https://img.shields.io/badge/AWS-000000?style=for-the-badge&logo=amazonwebservices&logoColor=FF9900"/> <img src="https://img.shields.io/badge/Docker-000000?style=for-the-badge&logo=docker&logoColor=2496ED"/> <img src="https://img.shields.io/badge/Kubernetes-000000?style=for-the-badge&logo=kubernetes&logoColor=326CE5"/> <img src="https://img.shields.io/badge/Terraform-000000?style=for-the-badge&logo=terraform&logoColor=844FBA"/> <img src="https://img.shields.io/badge/Jenkins-000000?style=for-the-badge&logo=jenkins&logoColor=D24939"/> <img src="https://img.shields.io/badge/GitHub%20Actions-000000?style=for-the-badge&logo=githubactions&logoColor=2088FF"/>

<img src="https://img.shields.io/badge/Prometheus-000000?style=for-the-badge&logo=prometheus&logoColor=E6522C"/> <img src="https://img.shields.io/badge/Grafana-000000?style=for-the-badge&logo=grafana&logoColor=F46800"/>

## Links

[![Blog](https://img.shields.io/badge/Notion%20Blog-000000?style=for-the-badge&logo=notion&logoColor=white)](https://seunghyun-blog.notion.site/90bc2da92c364613b6a8f4c18e4c9f40)

<br/>

<div align="center">

![footer](https://svg-banners.vercel.app/api?type=glitch&text1=Backend&width=800&height=200)
</div>
