
```mermaid
sequenceDiagram
    Client->>+Server: /v0/auth/login 요청
    Server-->>+42API: 42 로그인 페이지 요청
    42API-->>-Server: 42 로그인 페이지 주소 응답
    Server-->>-Client: 42 로그인 페이지 Redirection
    Client->>+42API: 42 로그인
    42API-->>-Client: 지정한 URI Redirection & 인가코드 응답
    Client->>+Server: 인가코드 전송
    Server->>+42API: 인가코드로 해당 사용자 Token 발급
    42API-->>-Server: 사용자 Token 발급
    Server->>+42API: Token으로 사용자 정보 조회
    42API-->>-Server: 사용자 정보 응답
    Server-->Server: 사용자 정보 DB 조회
    alt DB에 저장된 사용자가 아닌 경우
        Server-->Client: 403 Forbidden 응답
    end
    Server-->>-Client: /v0/socket/syn Redirection
    Client->>+Server: /v0/socket/syn 요청
    Server-->>-Client: 메인 페이지 Redirection
```