# @Transactional 롤백 조건
- RuntimeException과 Error는 롤백되고 체크 예외는 롤백되지 않고 커밋됨.
- 체크 예외를 롤백하려면 @Transactional(rollbackFor = Exception.class)를 사용해야됨.
- 내 프로젝트: CustomException이 RuntimeException을 상속해서 롤백됨. 롤백이 끝난 뒤 컨트롤러의 catch에서 새 트랜잭션으로 FAILED를 기록함.

```java
public class CustomException extends RuntimeException { ... }   // 런타임 예외 → 롤백 대상

try {
    updated = jobService.markSucceeded(jobId, request.getOutputKey());  // 여기서 롤백
} catch (CustomException e) {
    jobService.markFailed(jobId, e.getMessage());                       // 롤백 끝난 뒤 새 트랜잭션
    throw e;
}
```
