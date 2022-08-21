## 🛠 동시성 문제 (Concurrency) 발생

### 🎈 문제 발생
게시물 상세 조회시 여러명(N)이 동시에 접근하였더니, 조회수가 N이 오르지 않고, N 미만의 숫자가 오름 (조회수, 북마크 수, 댓글 수 등에 동시성 이슈 확인)
   

### 🎈 문제 이해
PostgreSQL은 기본적으로 READ COMMITTED의 Transaction 격리 환경을 가지고 있어, 한 유저의 Transaction이 값을 수정 중이더라도, 다른 유저의 Transaction이 접근 가능하고, commit 되기 전, 순차적으로 commit에 더하는 것이 아닌, 이전 commit 값을 같이 바라보고 같은 값으로 수정하게 되는 현상 발생
   

### 🎈 문제 해결 방법
Django에서 제공해주는 F Method 활용하여 Python 메모리 로드 없이 DB단에서 즉석 반영하게 함. 총 3건 (조회수, 북마크 수, 댓글 수) 에 적용하였고, Curl 메소드로 테스트시 정상적으로 실행되는 것 확인.
   

![image](https://user-images.githubusercontent.com/33525798/185803509-e76fd179-c814-47e7-9e8b-bf44d92d04df.png)


### 🎈 트랜잭션 정리 문헌
- https://yubi5050.tistory.com/135
