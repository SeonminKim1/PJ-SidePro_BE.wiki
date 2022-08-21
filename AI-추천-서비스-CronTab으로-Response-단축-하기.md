## 🛠 AI 추천 서비스 CronTab으로 Response 단축 하기


### 🎈 사용 배경
AI Model의 추론 작업이 필요한 서비스들은 모델이 규모가 큰 경우 기본적으로 오랜 응답 시간을 요구할 수 있음.



### 🎈 목표
추론 시스템의 가장 큰 병목을 차지할 수 있는 (AI 알고리즘 계산 시간 + DB Query 일부) 시간을 CronTab으로 작업하여, 부하를 분산시캄



### 🎈 결과
- 기본 AI 추천 서비스를 위해서는 아래 이미지의 1~6 로직 수행 필요
- 수정 전 : 1~6 단일 서버에서 실행
- 수정 후
   - (Cron.py) CronTab에서 일정 시간마다 (1~3 진행 : AI 알고리즘 계산 + DB Query 일부)
   - (Views.py) 사용자 요청시에는 4~6만 진행하여 응답


![image](https://user-images.githubusercontent.com/33525798/185805312-fca483e1-2f6d-480b-85c9-7d23eb21cd31.png)