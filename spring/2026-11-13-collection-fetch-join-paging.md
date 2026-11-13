# 컬렉션 fetch join과 페이징
- 일대다인 컬렉션을 fetch join하면 DB결과 행이 늘어남. 팀 2개에 회원이 3명씩 있으면 6행이 만들어짐.
- 행이 늘어났기 때문에 DB에는 LIMIT를 걸 수 없음. Hibernate는 DB에서 전부 가져온 다음, 메모리에서 페이징하고, 경고 로그를 남김.
- 컬렉션 + 페이징이면 fetch join 대신 배치 사이즈를 사용.
> 예시 코드 (실제 프로젝트 코드 아님)
```java
@Entity
class Team {
    @OneToMany(mappedBy = "team")
    List<Member> members;   // 일대다 컬렉션
}

// ❌ 위험: 컬렉션 fetch join + 페이징
@Query("select t from Team t join fetch t.members")
Page<Team> findAllWithMembers(Pageable pageable);
// → 경고: firstResult/maxResults specified with collection fetch; applying in memory
// → 팀 전체를 메모리에 올린 뒤 페이징
```

```yaml
# ✅ 해결: fetch join 빼고 배치 사이즈 설정
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100
```

```java
// 팀만 페이징 (DB에서 LIMIT 정상 적용)
Page<Team> findAll(Pageable pageable);
// 회원은 접근할 때 IN 쿼리로 모아서 조회
```