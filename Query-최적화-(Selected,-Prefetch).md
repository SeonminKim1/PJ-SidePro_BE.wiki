## 🛠 AI 추천 서비스 CronTab으로 Response Time 개선하기

🎈 Query 최적화
- Selected, Prefetch를 이용한 사전 로딩
- Performance 체크를 위한 Query Debugger 사용 
- 테스트 시나리오 가정 및 UnitTest 환경 성능 비교 
- Caching을 통해 DB Connection Query가 더 적게 호출 됨

테스트 시나리오 가정
- 유저 100명 / 프로젝트 1000개
- 채팅 룸 100개 / 채팅 개수 2000개
- 유저 당 프로젝트 10개 / 채팅룸 당 채팅 20개 / 유저별 채팅 10개

Query 최적화 실험결과 
- 총 6건의 최적화 사례
- Query 총 개수 : 4872 => 35 
- Query 총 시간 : 11.13초 => 2.81초
- 실험 링크 : ( [노션링크](https://www.notion.so/3a4df92a56c643368ea37a563474f1fb?v=ceef94d3c8dc4e2b9592f1e3bad4f9cb) )