# 복습 퀴즈 (롤백, readOnly, 조인, 페이징)

## 1. 체크 예외도 롤백하려면
- @Transactional(rollbackFor = Exception.class)을 사용.

## 2. readOnly에서 값을 바꾸면
- UPDATE가 안나간다. readOnly는 커밋할 떄 flush가 일어나지 않음. DB에 반영이 안됨.

## 3. fetch join과 @EntityGraph의 조인 방식
- ~~처음엔 못 씀~~ -> fetch join은 기본이 INNER, @EntityGraph는 LEFT OUTER임. null인 행이 빠지는 건 fetch join

## 4. 컬렉션 fetch join + 페이징
- ~~DB가 반영될 때~~ -> 조회 결과 행이 늘어남. 배치 사이즈를 사용함.