
```mermaid
sequenceDiagram
    Client->>Server: 1. /v0/auth/login 요청
    Server->>42API: 2. 로그인 페이지 요청
    42API-->>Client: 3. 로그인 페이지 Redirection
    Client->>42API: 4. 42 로그인
    42API-->>Client: 5. 지정한 URI Redirection
    Client->>Server: 6. 인가코드 전송
    Server->>42API: 7. 인가코드로 해당 사용자 Token 발급
    42API-->>Server: 8. 사용자 Token 발급
    Server->>42API: 9. Token으로 사용자 정보 조회
    42API-->>Server: 10. 사용자 정보 응답
    Server-->Server: 11. 사용자 정보 DB 조회
    alt DB에 저장된 사용자가 아닌 경우
        Server-->Client: 403 Forbidden 응답
    end
    Server-->>Client: 12. /v0/socket/syn Redirection
    Client->>Server: 13. /v0/socket/syn 요청
    Server-->>Client: 14. 메인 페이지 Redirection
```