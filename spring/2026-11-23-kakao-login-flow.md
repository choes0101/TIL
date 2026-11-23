# 내 프로젝트의 카카오 로그인 흐름
- code → 카카오 토큰 → 사용자 정보 → findByKakaoUserId로 우리 DB 확인
- 기존 회원 → 액세스 + 리프레시 토큰 발급 / 신규 회원 → signupToken 발급 → 추가 정보 받고 가입
- signupToken을 쓰는 이유: 닉네임 같은 추가 정보가 필요하고, 카카오 회원 번호 위조를 막기 위해. 가입만 할 수 있는 토큰.
- (OAuth를 쓰면 왜 비밀번호를 안 받는지: 내 말로 한 줄)
- 카카오 로그인으로는 얻을 수 없는 정보를 위해 회원가입용 임시 토큰을 발급함
> 내 프로젝트 (AuthService.kakaoLogin)
```java
KakaoTokenResponseDto kakaoTokens = kakaoAuthService.getKakaoTokens(code, redirectUri);
KakaoUserInfoResponseDto userInfo = kakaoAuthService.getKakaoUserInfo(kakaoTokens.getAccessToken());
String kakaoUserId = userInfo.getId().toString();

Optional<Member> optionalMember = memberRepository.findByKakaoUserId(kakaoUserId);
if (optionalMember.isPresent()) {
    TokenResponseDto tokens = createAndSaveToken(optionalMember.get());   // 기존 회원: 우리 JWT
} else {
    String signupToken = jwtProvider.createSignupToken(kakaoUserId);       // 신규 회원: 가입용 임시 토큰
}
```