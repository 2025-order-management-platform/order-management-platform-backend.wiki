

## [API 명세서](https://www.notion.so/teamsparta/API-1982dc3ef51480aaa507eb7192babbb3)

- URI 설계 및 RESTful 설계: 리소스 기반의 RESTful API 설계를 통해 직관적인 URL을 사용하여 유저 시나리오에 맞게 설계했습니다.
- 관리자 전용 엔드포인트: 관리자의 권한을 분리하여 별도 엔드포인트를 두어 보안을 강화했습니다.
- PATCH 대신 DELETE 사용 이유: 주문 취소는 상태 변경이므로 PATCH를 사용해 리소스를 삭제하지 않고 상태만 수정하도록 했습니다.