# Dockerfile 기본
- Dockerfile은 이미지를 만드는 설계도의 설계도, docker build를 하면 Dockerfile을 실행해서 이미지를 만듦.
- FROM, WORKDIR, COPY는 빌드할 때, ENTRYPOINT는 컨테이너를 켤 때 사용.
- jar만 바꾸고 run하면 옛날 코드로 실행되고, 이미지를 다시 빌드해야 새 코드가 실행됨.
> 예시 코드 (Spring Boot)
```dockerfile
FROM eclipse-temurin:17-jre              # 바탕 이미지: Java 17 실행 환경 (빌드할 때)
WORKDIR /app                             # 컨테이너 안 작업 폴더 (빌드할 때)
COPY build/libs/app.jar app.jar          # 내 jar를 이미지 안으로 복사 (빌드할 때)
EXPOSE 8080                              # 8080 포트를 쓴다고 표시
ENTRYPOINT ["java", "-jar", "app.jar"]   # 컨테이너가 켜질 때 실행
```