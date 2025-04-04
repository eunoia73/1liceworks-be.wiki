# ⚙️ 시퀀스 다이어그램

## 캘린더 기능

### 1. 일정 생성
```mermaid
sequenceDiagram
    participant User
    participant Client
    participant Server
    participant Database

    User->>Client: "+ 만들기" 버튼 클릭 or 날짜 클릭
    Client->>Server: POST /api/calendar/my-events
    Note over Client, Server: 토큰, 일정 정보 (제목, 날짜, 시간, 공개 범위, 팀/개인)
    
    Server->>Server: 토큰 유효성 검사
    alt 토큰이 유효하지 않음
        Server->>Client: 401 Unauthorized
        Client->>User: 적절한 메세지 표시
    else 토큰이 유효함
        Server->>Database: 일정 데이터 저장
        Database-->>Server: 일정 저장 완료
        Server-->>Client: 201 Created
        Client-->>User: 캘린더 화면 업데이트
    end

```

### 2. 일정 검색
```mermaid
sequenceDiagram
    participant User
    participant Client
    participant Server
    participant Database

    User->>Client: 검색창에 키워드 입력
    Client->>Server: GET /api/calendar/find-events?keyword={keyword}&calendarIds={calendarIds}
    Note over Client, Server: 토큰, 검색 키워드 (일정 제목)

    Server->>Server: 토큰 유효성 검사
    alt 토큰이 유효하지 않음
        Server->>Client: 401 Unauthorized
        Client->>User: 적절한 메세지 표시
    else 토큰이 유효함
        Server->>Database: 검색어 기반 일정 조회
        Database-->>Server: 검색 결과 반환
        Server-->>Client: 200 OK
        Client-->>User: 검색된 일정 목록 표시
    end

```



## 알림 기능
### 1. SSE 기반 알림 시스템

```mermaid
sequenceDiagram
    participant User
    participant Client 
    participant Server
    participant DB

    Note over Client, Server: SSE 기반 알림 시스템
    
    %% SSE 연결 시작
    User->>Client: 로그인 요청 및 로그인 완료
    Client->>Server: GET api/notification/subscribe (SSE 연결)
    Server-->>Client: HTTP 200 OK + text/event-stream

    %% 새로운 알림 발생
    loop 새로운 알림 발생
        Server->>DB: 새로운 알림 저장
        DB-->>Server: 저장 완료
        Server-->>Client: data: 새로운 알림 이벤트
    end

    Client->>Client: 알림 UI 업데이트

    %% 알림 읽음 처리 API
    User->>Client: 알림 조회화면 클릭
    Client->>Server: GET api/notification (알림 조회 및 읽음 요청)
    Server->>DB: 알림 상태 '읽음'으로 업데이트
    DB-->>Server: 업데이트 완료
    Server-->>Client: 200 OK, 알림 정보
    Client-->>User: 알림 조회 화면

    %% SSE 연결 종료
    User->>Client: 로그아웃
    Client->>Server: SSE 연결 종료 (사용자가 페이지를 벗어남)
    Server-->>Client: 연결 종료 완료
```

### 2. 웹훅 등록 및 알림 전송 기능

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant DB 
    participant Discord

    Note over Client, Server: 디스코드 웹훅 URL 등록
    
    %% 1. 클라이언트에서 웹훅 URL 등록 요청
    Client->>Server: POST /webhooks (디스코드 웹훅 URL 등록)
    Server->>DB: 웹훅 URL 저장
    DB-->>Server: 저장 완료
    Server-->>Client: 201 Created (웹훅 등록 완료)

    Note over Server, DB: 1분마다 일정 알림 체크 (Scheduler)

    %% 2. 서버에서 일정 알림 체크 (주기적 실행)
    loop 1분마다 실행 (Scheduler)
        Server->>DB: 알림 시간이 된 일정 조회
        DB-->>Server: 알림이 필요한 일정 반환
        alt 알림이 존재하는 경우
            loop 일정 개수만큼 반복
                Server->>Discord: POST {웹훅 URL} (알림 전송)
                Discord-->>Server: 200 OK (알림 수신 완료)
            end
        else 알림이 없는 경우
            Note over Server: 알림 전송 없이 대기
        end
    end
```

## AI 기능 

### 1. 자연어 기반 일정 생성 기능

```mermaid

sequenceDiagram
    participant User
    participant Client
    participant Server
    participant Ai Server
    participant Database

    
    User->>Client: 프롬프트 입력 후 버튼 클릭
    Client->>Server: POST /api/ai/generate_schedule
    Note over Client, Server: prompt, 토큰
    Server->>Server: 토큰 유효성 검사
    alt 토큰이 유효하지 않은 경우
        Server->>Client: 인증 오류 코드
        Client->>User: 토큰 인증 오류를 적절히 표현
    else 토큰이 유효한 경우
        Server->> Ai Server: prompt 기반 ai 요청
        Ai Server-->>Server: ai 서버 응답
        Server-->>Client: ai 기반으로 생성된 일정 정보 포맷 변환 및 반환
        Client-->>User: 정보가 채워진 일정 생성 화면
     end
        User->>Client: 일정 생성 버튼 클릭
        Client->>Server: POST /api/calendar/my-events
        Note over Client,Server: 일정 정보, 토큰
        Server->>Server: 토큰 유효성 검사
        alt 토큰이 유효하지 않은 경우
            Server->>Client: 인증 오류 코드
            Client->>User: 토큰 인증 오류를 적절히 표현
        else 토큰이 유효한 경우
            Server->>Database: 일정 생성
            Database-->>Server: 일정 저장 완료
            Server-->>Client: 생성된 일정 정보
            Client-->>User: 새로운 일정이 추가된 캘린더 화면
        end
   

   
```
### 2. 스마트 일정 등록 기능(빈 시간 찾기 기능)
- 팀 캘린더에서만 가능한 기능

```mermaid
sequenceDiagram
    participant User
    participant Client
    participant Server
    participant Ai Server
    participant Database

    User->>Client: 날짜, 참석자, 필요한 시간 선택 후 버튼 클릭
    Client->>Server: POST /api/ai/find_free_time
    Note over Client, Server: 날짜, 참석자, 필요한 시간, 토큰
    Server->>Server: 토큰 유효성 검사
    alt 토큰이 유효하지 않은 경우
        Server->>Client: 인증 오류 코드
        Client->>User: 토큰 인증 오류를 적절히 표현
    else 토큰이 유효한 경우
        Server->>Ai Server: 가능 시간 분석 요청
        Ai Server->>Server: AI 결과 응답 
        Server->>Server: AI 결과값 검증(일정 충돌 여부 확인)

        alt 가능한 시간이 없는 경우
            Server-->>Client: false 반환
            Client-->>User: 가능한 시간이 없다는 화면
        else 가능한 시간이 있는 경우
        
            Server-->>Client: 가능한 시간(ai 결과값) 포맷 변환 및 반환
            Client-->>User: 가능한 시간 보여주는 화면
        end
    end
    User->>Client: 한 개의 시간 선택, 일정 생성 버튼 클릭
        Client->>Server: POST /api/calendar/team-events
        Note over Client,Server: 일정 정보, 토큰
        Server->>Server: 토큰 유효성 검사
        alt 토큰이 유효하지 않은 경우
            Server->>Client: 인증 오류 코드
            Client->>User: 토큰 인증 오류를 적절히 표현
        else 토큰이 유효한 경우
            Server->>Database: 일정 생성
            Database-->>Server: 일정 저장 완료
            Server-->>Client: 생성된 일정 정보
            Client-->>User: 새로운 일정이 추가된 캘린더 화면
        end
   
```