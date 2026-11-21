# 액세스 토큰과 리프레시 토큰
- 액세스 토큰은 수명이 짧고 API 요청에 사용, 서버에 저장 안함
  리프레시 토큰은 수명이 길고 액세스 토큰 재발급에 사용, DB 또는 Redis에 저장
- 내 프로젝트는 DB(refresh_token 테이블), Redis는 재생 위치에 사용 (처음엔 Redis라고 착각)
- Redis는 TTL로 자동삭제, 속도가 빠름 / DB는 안전·인프라 간단, 로그아웃 = DB에서 삭제
- 로그아웃해도 액세스는 만료까지 유효 → 액세스 토큰을 짧은 수명으로 설정 또는 블랙리스트에 남은 수명만큼 넣기
> 내 프로젝트 (RefreshToken, DB 저장)
```java
@Entity
@Table(name = "refresh_token")
public class RefreshToken {
    @ManyToOne(fetch = FetchType.LAZY)
    private Member member;
    private String token;
}

public interface RefreshTokenRepository extends JpaRepository<RefreshToken, Long> {}
```