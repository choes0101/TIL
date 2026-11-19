# docker-compose
- 컨테이너 여러 개를 파일 하나로 띄우는 설정 파일, docker compose up 한 번이면 모든 컨테이너가 다 띄워짐
- 서비스 이름이 주소가 됨, localhost는 자기 자신(컨테이너)
- 데이터는 volumes에 담음, DB 데이터 보존
> 예시 (Spring 서버 + MySQL)
```yaml
services:
  app:
    build: .                        # Dockerfile로 이미지 빌드
    ports:
      - "8080:8080"                 # 내 컴퓨터 8080 → 컨테이너 8080
    depends_on:
      - db                          # db 먼저 실행
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/mydb   # localhost가 아니라 "db"

  db:
    image: mysql:8
    volumes:
      - db-data:/var/lib/mysql      # 컨테이너를 지워도 데이터 유지

volumes:
  db-data:
```