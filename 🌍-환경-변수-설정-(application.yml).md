
```bash
server:
  port: 8080

spring:
  servlet:
    multipart:
      enabled: true
      max-file-size: 10MB
      max-request-size: 10MB
  application:
    name: iliceworks-be

  cache:
	  type: redis
  data:
    redis:
      host: localhost
      port: 6379

  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
    properties:
      hibernate:
        format_sql: true
        dialect: org.hibernate.dialect.MySQLDialect
    defer-datasource-initialization: true

  datasource:
    username: "YOUR_USERNAME"
    password: "YOUR_PASSWORD"
    url: jdbc:mysql://localhost:9906/iliceworks?serverTimezone=UTC&characterEncoding=UTF-8
    driver-class-name: com.mysql.cj.jdbc.Driver

  mail:
    host: "YOUR_HOST"
    port: "YOUR_PORT"
    username: "YOUR_USERNAME"
    password: "YOUR_PASSWORD"
    properties:
      smtp:
        auth: true
        timeout: 5000
        starttls:
          enable: true
  cloud:
    compatibility-verifier:
      enabled: false

springdoc:
  api-docs:
    path: /api-docs  # API 문서 기본 경로
  swagger-ui:
    path: /swagger-ui.html  # Swagger UI 경로

token:
  secret: "YOUR_SECRET"
  access-token-expiration: 600000  # 10분 (밀리초)
  refresh-token-expiration: 1  # 1시간 (시간)
  
firebase:
  storage:
    bucket-name: "YOUR_BUCKET_NAME"
    json-path: "YOUR_JSON_PATH"
    
ai:
  flask-url: "YOUR_FLASK_URL"
  
google:
  api-key: "YOUR_API_KEY"
  google-korea-holiday-id: ko.south_korea#holiday@group.v.calendar.google.com
```
