# 영속성 컨텍스트

## 1차 캐시
- 같은 트랜잭션 내에서 같은 id를 조회하면 쿼리는 처음 한 번만 나가고 
  그 다음부터는 1차 캐시에서 가져온다. 이 둘을 == 로 비교하면 참이다(주소가 같다). 

## 변경 감지
- 커밋 직전 flush 시점에 스냅샷과 엔티티의 최종 값을 비교해서, 다르면 UPDATE를 만든다.
  중간에 바뀌었다가 원래 값으로 돌아오면 UPDATE는 나가지 않는다.
```java
//(예시 코드, 실제 프로젝트 코드 아님)
@Transactional
public void changeName() {
    Member a = memberRepository.findById(1L).get();   // SELECT 1번 + 스냅샷 저장
    Member b = memberRepository.findById(1L).get();   // 1차 캐시 → 쿼리 없음, a == b
    a.setName("영희");                                 // save() 안 불러도
}                                                     // 커밋 직전 flush → UPDATE
```
## flush와 commit
- flush가 발생하면 SQL이 전송된다. 커밋이 되면 DB에 값이 확정되고, 
  롤백되면 DB는 기존 값으로 돌아간다.

## 내 테스트 (StoryRepositoryTest)
- flush를 먼저 해서 저장한 데이터를 DB에 보낸다. (clear를 먼저 하면 데이터가 사라질 수 있다)
- 그다음 clear로 1차 캐시를 비워야 조회할 때 DB에 쿼리가 나가고 N+1을 측정할 수 있다.
```java
// (예시 코드, 실제 프로젝트 코드 아님)
@BeforeEach
void setUp() {
    // 회원 100명, 동화 100개 save
    em.flush();   // ① DB로 보내기 (먼저)
    em.clear();   // ② 1차 캐시 비우기 (나중) → 이후 조회가 진짜 DB로 감
}
```