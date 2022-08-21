## 🛠 MYSQL vs PostgreSQL 
- MVCC (Multi-Version-Concurrency-Control) 패턴인 PostgreSQL을 선택
- SidePro에는 동시성 이슈 고려와 Faker DB를 이용한 많은 유저가 이용하는 테스트 시나리오를 가정하므로, MVCC 패턴을 가진 PostgreSQL을 선택

### 🎈 참고 문서 
- [[RDBMS] PostgreSQL vs MySQL 차이 (fear. 버전을 막론하고)](https://uminoh.tistory.com/32)
- [MVCC 메커니즘](https://neulpeumbomin.tistory.com/10)

