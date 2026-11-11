# @EntityGraph
- fetch join과 다르게 JPQL을 쓰지 않고 쿼리 한 번에 값을 같이 가져오는 어노테이션.
  attributePaths에 같이 가져올 필드 이름을 적음.
- fetch join은 기본이 INNER, @EntityGraph는 LEFT OUTER 방식을 사용. 
  양쪽 테이블에 짝이 없는 행을 없애는지 null로 남기는지의 차이.
- 내 프로젝트는 fetch join 방식이라 작성자가 null인 동화는 목록에서 빠짐.

> 예시 코드 (실제 프로젝트 코드 아님)
```java
public interface OrderRepository extends JpaRepository<Order, Long> {

    // fetch join: JPQL 직접 작성, 기본 INNER JOIN → 회원 없는 주문은 빠짐
    @Query("select o from Order o join fetch o.member")
    List<Order> findAllWithMember();

    // @EntityGraph: JPQL 없이, LEFT OUTER JOIN → 회원 없는 주문도 나옴
    @EntityGraph(attributePaths = {"member"})
    List<Order> findAll();
}
```

> 내 프로젝트 (StoryRepository)
```java
// 현재 코드: INNER JOIN → 작성자가 null인 동화는 목록에서 빠짐
@Query("select s from Story s join fetch s.member")
List<Story> findAllWithMember();

// (바꾼다면) 작성자가 없어도 보여야 할 때
@Query("select s from Story s left join fetch s.member")
List<Story> findAllWithMember();
```