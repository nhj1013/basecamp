# 🏕 Basecamp — 종합 캠핑 플랫폼

캠핑장 예약부터 캠핑카 렌트, 중고거래, 동호회, 인스타형 소셜 피드(캠프스타그램)까지
캠핑에 필요한 모든 것을 한 곳에 모은 **종합 캠핑 플랫폼**입니다.

> 중앙정보기술인재개발원 풀스택 과정 **최종 팀 프로젝트** (2024.07 ~ 2024.08, 팀 불멍)
> 📑 [발표 자료 (PPT)](https://docs.google.com/presentation/d/1RWJB_2rXWARzTfIdeYQwL0tz0i_8m3oSgZvo9vWffok/edit)

## 🛠 Tech Stack

| 구분 | 기술 |
|---|---|
| Backend | Java 17, Spring Boot 3.2, MyBatis |
| Database | MariaDB |
| Frontend | Thymeleaf, HTML5, CSS3, JavaScript (Vanilla) |
| 협업 | Git · GitHub, Figma |

## 📦 주요 도메인

- **캠핑장 (camp)** — 캠핑장 검색·상세·구역별 예약, 리뷰, 좋아요
- **캠핑카 (campingcar)** — 캠핑카 렌트 예약, 파트너(업체) 관리
- **캠프스타그램 (insta)** — 인스타그램 형태의 소셜 피드: 스토리, 팔로우, 해시태그, 댓글·대댓글
- **스토어 (store)** — 캠핑용품 쇼핑몰
- **중고거래 (second)** — 캠핑용품 중고거래 게시판
- **동호회 (club)** — 모임 개설·가입, 커뮤니티
- **회원 (user)** — 세션 기반 로그인, 마이페이지

## 🙋‍♀️ 담당 역할 (남현지)

- 전 페이지 공통 **하단바(footer)** 및 **LNB 탭** UI 개발
- **캠프스타그램(인스타 기반 소셜 플랫폼)** 담당 — 피드·스토리·팔로우·해시태그·댓글 기능 개발

## 🚀 실행 방법

```bash
# 1. MariaDB에 basecamp 데이터베이스 생성 후
#    src/main/resources/application.properties의 DB 접속 정보 수정

# 2. 실행
./gradlew bootRun

# 3. 접속
http://localhost:8888
```
