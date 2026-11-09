# @Transactional(readOnly = true)
- 조회 전용 트랜잭션. 스냅샷을 안 만들고 flush를 안 해서 변경 감지가 일어나지 않는다.
- 그래서 값을 바꿔도 UPDATE가 안 나가고, 조회 성능에 유리하다.
- 내 프로젝트: AdminService 클래스에 readOnly = true를 붙여 관리자 조회를 가볍게 했다.

```java
@Service
@Transactional(readOnly = true)   // 클래스 전체가 조회 전용 트랜잭션
public class AdminService {

    public List<AdminStoryResponseDto> getAllStories() {
        return storyRepository.findAllWithMember().stream()
            .map(AdminStoryResponseDto::from)
            .collect(Collectors.toList());
    }
}
```
