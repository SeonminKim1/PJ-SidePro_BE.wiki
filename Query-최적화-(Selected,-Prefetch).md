
## 🛠 테스트 시나리오 기반 Query 최적화하기


### 🎈 Query 최적화
- Django는 LazyLoading 특성 때문에, N+1 Problem 문제를 가짐
- Selected, Prefetch를 이용한 EagerLoading을 통해 연관 테이블을 미리 Caching하여 DB Query가 더 적게 호출됨
- 테스트 시나리오 가정하여 최적화 전·후 성능 비교 
- Query Profiling Tool : Query Debugger 


### 🎈 테스트 시나리오 가정
- 유저(User) 100명 & 프로젝트(Project) 1000개
  - 유저(User)별 프로젝트(Project) 10개
- 채팅 룸(Room) 100개 & 채팅(Chat) 2000개
   - 유저(User)별 채팅(Chat) 10개
   - 채팅룸(Room) 별 채팅(Chat) 20개


### 🎈 Query 최적화 실험결과 
- 총 6건의 최적화 사례
- Query 총 개수 : 4872개 => 35개
- Query 총 시간 : 11.13초 => 2.81초
- 실험 링크 : ( [노션링크](https://www.notion.so/3a4df92a56c643368ea37a563474f1fb?v=ceef94d3c8dc4e2b9592f1e3bad4f9cb) )


### 🎈 코드 비교

![image](https://user-images.githubusercontent.com/33525798/206880514-1a23a5e1-9231-453e-a809-3b88708ebf5a.png)