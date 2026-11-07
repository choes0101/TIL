# 프록시, 전파, 잠금

## 프록시와 자기 호출
- 프록시는 @Transactional이 붙은 메서드가 있을 때 클래스(빈) 단위로 만들어짐.
- this로 부르면 같은 클래스 내에서는 프록시를 거치지 않고 바로 실행되기 때문에 @Transactional이 무시됨.

## 전파 옵션
- REQUIRED: 안쪽에서 예외가 나면 트랜잭션에 rollback-only 표시가 남고,
  바깥이 예외를 잡아도 커밋할 때 전체가 롤백되어 UnexpectedRollbackException이 터진다.
- REQUIRES_NEW: 기존 트랜잭션을 잠시 보류하고 새 물리 트랜잭션을 연다.
  그래서 안쪽만 롤백되고 바깥은 커밋될 수 있다.

> 예시 코드 (실제 프로젝트 코드 아님)
```java
@Transactional
public void order() {
    orderRepo.save(order);
    try {
        pointService.addPoint();      // REQUIRED, 안에서 런타임 예외 → rollback-only 표시
    } catch (RuntimeException e) { }  // 잡아도
}                                     // 커밋 시점에 전체 롤백 + UnexpectedRollbackException

// 해결: 안쪽을 분리
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void addPoint() { ... }        // 포인트만 롤백, 주문은 커밋
```

## 잠금과 교착
- 교착 상태를 막기 위해선 행을 잠그는 순서를 같게 만든다.
- 같은 스레드에서 REQUIRES_NEW로 같은 행을 수정하면, 안쪽은 바깥의 잠금을 기다리고
  바깥은 안쪽이 끝나길 기다려 서로 멈춘다.
  DB는 바깥이 자바 코드에서 기다리는 걸 몰라서 교착으로 감지하지 못하고,
  잠금 대기 시간이 끝날 때까지 기다린다.
- REQUIRES_NEW라도 다른 행을 수정하면 멈추지 않는다. (실패 로그처럼 꼭 남겨야 하는 기록에 쓰임)

> 예시 코드 (실제 프로젝트 코드 아님)
```java
// ❌ 서로 멈춤: 바깥이 잠근 Job 행을 안쪽에서 다시 수정
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void markFailed(UUID jobId) {
    jobRepository.markFailed(jobId, ...);   // 같은 Job 행 → 바깥 잠금 대기
}

// ✅ 안 멈춤: 다른 테이블에 새 행
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void saveErrorLog(UUID jobId, String msg) {
    errorLogRepository.save(new JobErrorLog(jobId, msg));
}

```
