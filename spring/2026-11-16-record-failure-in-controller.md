# 컨트롤러에서 실패를 기록하는 이유
- 프록시가 트랜잭션 A를 롤백으로 끝냄 → A가 끝났으니 잠금 풀림 → catch 도착 → 새 트랜잭션 B 시작
- REQUIRES_NEW와 다른 점은 A가 완전히 끝난 뒤에 B가 시작되기 때문에 멈출 일이 없음.
- 컨트롤러에 @Transactional 붙이면 → markFailed()도 참여, rollback-only 때문에 FAILED도 롤백
> 내 프로젝트 (WorkerJobController, 트랜잭션 없음)
```java
try {
    updated = jobService.markSucceeded(jobId, request.getOutputKey());  // 트랜잭션 A, 여기서 롤백
} catch (CustomException e) {
    jobService.markFailed(jobId, e.getMessage());                       // A가 끝난 뒤 새 트랜잭션 B
    throw e;
}
```