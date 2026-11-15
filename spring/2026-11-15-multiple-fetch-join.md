# 연관관계가 여러 개일 때 fetch join
- ManyToOne은 단건 연관관계라서 행이 안 늘어남. ManyToOne은 단건 연관관계라서 fetch join해도 행이 안 늘어남. 그래서 여러 개를 한 번에 fetch join할 수 있고 페이징도 가능.
- 컬렉션은 fetch join을 하나까지만 쓸 수 있음. 두 개를 같이 걸면 MultipleBagFetchException을 던짐.
- 주문이 100개이고, 회원 100명과 상품 100개가 전부 다르다면, (fetch join이 없는 지금 코드 기준, 실습에서 테스트로 확인 예정)
  주문 조회 1번 + 회원 조회 100번 + 상품 조회 100번 = 총 201번.
- 내 프로젝트에서는 오디오북이 100개이고 동화, 회원, 캐릭터가 전부 다름.
  오디오북 조회 1번 + 동화 100번 + 회원 100번 + 캐릭터 100번 = 총 301번.
> 예시 코드 (실제 프로젝트 코드 아님)
```java
@Entity
class Order {
@ManyToOne(fetch = FetchType.LAZY) Member member;     // 다대일
@ManyToOne(fetch = FetchType.LAZY) Product product;   // 다대일
}

@Query("select o from Order o join fetch o.member join fetch o.product")
List<Order> findAllWithMemberAndProduct();
```