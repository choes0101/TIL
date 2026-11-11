# default_batch_fetch_size
- 배치 사이즈는 엔티티를 하나씩 따로 조회하지 않고 여러 개를 모아서 IN으로 한꺼번에 조회함.
 설정 한 줄로 가능.
- 주문이 250개, 배치 사이즈가 100, 주문 조회 1, 회원 100명, 100명, 50명 총 쿼리 4번이 나감.
- fetch join은 쿼리 1번이지만 쿼리마다 따로 작성해야 하고, 컬렉션을 fetch join하면 페이징이 위험하다.
- 배치 사이즈는 쿼리가 조금 더 나가지만 설정 한 줄로 전체에 적용되고 페이징과 같이 써도 문제없다.
  그래서 배치 사이즈를 기본으로 두고 꼭 필요한 곳만 fetch join을 쓴다.
> 설정
```yaml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100
```

> 쿼리 비교 (주문 100개, 회원 100명)
```sql
-- 배치 사이즈 없음: 1 + 100 = 101번
select * from orders;
select * from member where id = 1;
select * from member where id = 2;
...

-- 배치 사이즈 100: 2번
select * from orders;
select * from member where id in (1, 2, 3, ..., 100);
```