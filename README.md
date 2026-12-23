# 박승훈 · Seunghoon Park

**Backend Developer · Java & Spring Boot**

매장 리뷰를 분석하는 배치와 도서 관리 서비스의 인증·권한 처리를 구현했습니다.  
팀 프로젝트에서는 API 명세를 함께 작성하고, 팀원들이 각자 작업한 기능을 Git으로 합치는 과정을 도왔습니다.

## 프로젝트

### [Market Poke](https://github.com/thadus2/Market-Poke) · 매장 리뷰 분석

매장마다 미분석 리뷰가 30건 이상 쌓이면 오래된 순으로 30건을 묶어 FastAPI에 보내는 배치를 구현했습니다. 한 매장의 분석이 실패해도 다음 매장을 처리하도록 예외 처리 범위를 매장별로 나눴습니다.

[배치 실행과 예외 처리](https://github.com/AIVLE-07-20-big-project/BP20-BE/blob/30e521c1ba9eca9d7f830be66e0b38e39e0b9ae4/src/main/java/com/bp20/backend/api/review/service/ReviewAnalysisScheduler.java#L15-L48) · [리뷰 조회 코드](https://github.com/AIVLE-07-20-big-project/BP20-BE/blob/30e521c1ba9eca9d7f830be66e0b38e39e0b9ae4/src/main/java/com/bp20/backend/api/review/service/ReviewAnalysisService.java#L62-L75) · [모델 학습과 평가](https://github.com/thadus2/Market-Poke#5-모델-평가)

### [AI Books](https://github.com/thadus2/AI-Books) · 도서 관리 서비스

9인 팀을 이끌며 백엔드를 개발했습니다. 회원별 좋아요 기록과 도서별 집계값을 한 트랜잭션에서 변경하고, 도서 수정·삭제 시 로그인한 회원이 등록자인지 확인했습니다.

[좋아요와 권한 검사 구현 커밋](https://github.com/thadus2/5th-mini-proj/commit/458201dab435755f79acb751cc021ae4b413992a) · [JWT 인증 필터](https://github.com/thadus2/5th-mini-proj/blob/16328408796cc641cefee03569f09612cc245122/backend/bookapp/src/main/java/com/aivle/bookapp/config/jwt/JwtAuthenticationFilter.java#L22-L42)

### [RoutePick](https://github.com/thadus2/RoutePick) · 대화형 장소 추천 지도

Spring Boot에서 Gemini API를 호출하고, React에서 추천 장소를 카드로 표시했습니다. 사용자가 버튼을 누르면 카카오 로컬 API로 각 장소를 검색해 지도에 한 번에 보여 줍니다.

[Gemini 응답 처리](https://github.com/givenjun/routepick/blob/979a16a22e48d20ec916f73cf7b1f3a3fabf4f00/board-back/src/main/java/com/capstone/board_back/service/GeminiService.java#L197-L218) · [지도 연동 구현 커밋](https://github.com/givenjun/routepick/commit/56fda7a655e4a66d0e56e004a9d24a408eac1378)

## 기술 스택

**Backend**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square)

**함께 사용한 기술**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## 알고리즘 풀이

[Programmers](https://github.com/thadus2/programmers-solution) · [CodeTree](https://github.com/thadus2/code-tree)
