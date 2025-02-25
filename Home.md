**[목차]** 

## 프로젝트 간단 소개

이번 프로젝트는 음식 주문 관리 플랫폼을 개발하는 것으로, 고객이 온라인과 오프라인에서 음식을 주문하고, 음식점은 이를 관리하며 결제와 주문 내역을 처리하는 시스템을 구축합니다. 프로젝트의 주요 목표는 효율적인 주문 관리와 사용자 경험 개선을 위한 시스템을 개발하는 것입니다.

## 시스템 설계 문서 (System Design Document)
* [ERD 설계](https://github.com/2025-order-management-platform/order-management-platform-backend/wiki/ERD-%EC%84%A4%EA%B3%84)
* [API 명세서](https://github.com/2025-order-management-platform/order-management-platform-backend/wiki/API-%EB%AA%85%EC%84%B8%EC%84%9C)
* [테이블 명세서](https://github.com/2025-order-management-platform/order-management-platform-backend/wiki/%ED%85%8C%EC%9D%B4%EB%B8%94-%EB%AA%85%EC%84%B8%EC%84%9C)
* [인프라 명세서](https://github.com/2025-order-management-platform/order-management-platform-backend/wiki/%EC%9D%B8%ED%94%84%EB%9D%BC-%EB%AA%85%EC%84%B8%EC%84%9C)

## 어려웠던 점과 해결 방안
1. @Value 어노테이션의 injection Error
2. 상점 통합 검색 쿼리dsl N + 1 문제 : 
- 상점 통합 검색 시 N + 1 문제가 발생하는 원인은, 상점의 평점을 계산하기 위해 해당 상점의 주문들과 각 주문의 리뷰들의 평점을 전부 가져와 평균을 내야 하기 때문
- 이를 해결하기 위해 fetch join을 사용하면 한 번의 쿼리로 모든 데이터를 가져올 수 있지만, 두 번 이상 조인(fetch join) 적용 시 MultipleBagException이 발생하여 적용이 어려움
- 대안으로 @BatchSize 설정으로 WHERE IN 절을 활용하여 일정 크기의 데이터를 한 번에 조회하도록 개선, 이 방법을 적용한 결과, 기존 SQL문 대비 약 40%의 쿼리 호출 감소 효과를 보였으며, 완벽한 해결책은 아니지만 N + 1 문제를 일정 부분 개선할 수 있었음.

## 성공적인 부분과 그 이유
1. 공통 에러 처리 및 코드 일관성 유지를 위해 BaseEntity 사용
2. 팀원의 강점을 고려한 업무 배분
3. 주기적인 스크럼 및 원활한 진행상황 공유
4. 코드 리뷰를 통해 도메인 지식 공유 및 코드 품질 개선

## 협업 간 발생한 문제와 해결방안
- 작업의 우선순위 미정 
- User 도메인 브랜치로 머지 중 충돌 발생
  - 자주 PR을 올리고 머지하여 최신 상태를 유지했어야 했지만, 이를 소홀히 하면서 충돌이 발생
  - 이 문제를 해결하기 위해 PR을 자주 올리고, 충돌이 발생하면 최대한 빨리 논의하여 해결하는 방식으로 대응
- 연관 관계의 DB 도메인의 api 기능 구현의 어려움 
  - PR을 빠르게 최신화 하지 않고 merge를 너무 늦게해서 다른 도메인의 정보를 받아야 하는 기능들을 구성할 때 어려움
  - 팀원들의 PR 내용과 각 팀원들이 공유 사항을 매 아침마다 스크럼을 통해 공유, merge 할 때 수정 사항이 많이 나오지 않음
## 팀 프로젝트를 진행하며 느낀 점

최호진 : 개발 요구사항 및 유저 시나리오에 대한 내용에 대해서는 다루면 다룰수록 명확한 기능 구현에 도움이 되는 것을 깨닫게 되었으며, 

전주호 : 논의가 필요한 부분들을 더 적극적으로 말하고 논의해야 프로젝트의 방향성이 더 알맞게 흐를 수 있다고 느꼈습니다. 
         또한, 아무리 급해도 초반에 많은 약속을 할 수록 후에 논의할 내용이 더 줄어들 것 같다고 느꼈습니다!

오혜민 : 

주재일 :
