## Query 최적화
⚔ DRF ORM select_related(), prefetch_related()를 이용하여 쿼리 최적화 진행
 - 지연로딩을 사용할 경우 연관관계가 있는 엔티티가 필요한 경우라면, Select 쿼리를 여러번 수행해서 엔티티를 조회하게 되므로
따라서 성능에 문제가 생길 수 있다. select_related, prefetch_related를 사용하여 즉시로딩 (Eager Loading)하여 쿼리를 최적화하였습니다.

![image](https://user-images.githubusercontent.com/87006912/186122633-6559c12d-e530-4f30-9ffe-ad3a807738ae.png)


⚔ Transaction을 이용한 DB의 신뢰성, 안정성 확보
 - 통신 도중 연결이 끊긴다거나 오류 발생 시 여러개의 insert, update 쿼리가 발생될 때 중간 과정에 끊길 경우 DB데이터에 대한 신뢰성이 깨질 수 있기 때문에
@transaction.atomic을 이용해서 SAVEPOINT를 이용하여 모든 쿼리가 성공했을 때 DB에 반영되도록 하게 만들었습니다.
![image](https://user-images.githubusercontent.com/87006912/186122706-651ce0ff-5500-4e21-9e6c-aa0c467ed1c3.png)


블로그 정리내용(https://psb6604.tistory.com/69)