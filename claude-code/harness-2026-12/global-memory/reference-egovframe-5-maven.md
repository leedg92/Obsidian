---
name: reference-egovframe-5-maven
description: eGov 5.0 Maven 좌표가 바뀌었다(artifactId egovframe-rte-*), 저장소는 curl 기본 UA 차단. Boot 3.5와 함께 쓸 때 로깅 충돌 처리
metadata:
  type: reference
---

- 5.0.x artifactId는 `egovframe-rte-fdl-cmmn` 형태(4.x의 `org.egovframe.rte.fdl.cmmn` 아님). groupId `org.egovframe.rte`, 2026-10-08 최신 5.0.2(Spring 6.2.11, Boot 3.5와 맞음)
- 저장소 `https://maven.egovframe.go.kr/maven/`. curl 기본 UA는 "Request Blocked"(400)라 404·400만 보고 없다고 단정하지 말 것. `mvn dependency:get`으로 확인
- `egovframe-rte-fdl-logging`이 log4j2를 끌고 와 Boot 기본 logback과 충돌해 기동 실패. 스타터마다 `spring-boot-starter-logging` 제외 + `spring-boot-starter-log4j2`
- `EgovAbstractServiceImpl`은 `messageSource`·`leaveaTrace` 빈, `EgovAbstractMapper`는 `sqlSession`(SqlSessionFactory) 빈을 이름으로 요구
- 적용 예: 포트링크 설치본 리포(`terminal-agent/portlink/*`)
