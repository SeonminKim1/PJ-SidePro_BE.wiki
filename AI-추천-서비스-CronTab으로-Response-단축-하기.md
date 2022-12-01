## 🛠 AI 추천 서비스 CronTab으로 Response Time 단축 하기


### 🎈 사용 배경
사용자의 요청에 **AI 모델 추론 작업이 필요한 서비스들은 긴 Response Time이 소요**될 수 있음.



### 🎈 목표
추론 시스템의 **가장 큰 병목을 차지하는 (AI 모델 추론 + DB Query) 시간을 CronTab으로 작업하여, 부하를 분산**함



### 🎈 구현
- AI 추천 서비스를 위해서는 아래 이미지의 1~6 로직 수행 필요
- 수정 전 : **사용자 요청시 1~6 실행**
- 수정 후
   - (Cron.py) CronTab에서 일정 시간마다 1~3 (AI 추론 + DB Query) 진행
   - (Views.py) 사용자 요청시 4~6 진행 및 응답


![image](https://user-images.githubusercontent.com/33525798/185805312-fca483e1-2f6d-480b-85c9-7d23eb21cd31.png)