## System Design Decisions
- OAuth2 Authorization Type 중 Authorization Code Grant 타입을 사용한다.
    - 개발하는 애플리케이션이 자체 백엔드 서비스를 갖춘 3-Tier Application으로 Credentials를 안전하게 보관하기에 적합하다고 판단.
- Access Token은 서버에 저장하며 클라이언트로 전달하지 않는다.
- Session Storage는 서버에서 관할하며 클라이언트에는 쿠키를 이용해 session id만 전달한다.

## Flowchart
```mermaid
sequenceDiagram
    actor John as John Burr
    participant FE as React Web Client
    participant BE as Spring API Server
    participant AUTH as Google Authorization Server
    participant RESOURCE as Google Resource Server
    par Access Token 생성
        John->>FE: 웹페이지 접속
        FE->>BE: 인증 필요한 API 요청
        BE->>FE: 401 Not Authenticated
        FE->> AUTH: 구글 로그인 페이지로 이동
        Note over FE, AUTH: Requires Client ID
        activate AUTH
        John->>AUTH: 구글 로그인 정보 입력 & 정보 제공 허용
        alt 로그인 / 인가 승인 실패
            AUTH->>FE: 4xx Authorization Failed
        else 로그인 및 인가 승인 완료
            AUTH->>FE: 302 Redirect to API (with Authorization Code)
        end
        deactivate AUTH
        FE->>BE: 세션 생성 요청(Authorization Code 전달)
        BE->>AUTH: Access Token 생성 요청
        Note over BE,AUTH: Requires Client ID, Client Secret, Authorization Code
        AUTH->>AUTH: Authorization Code 검증
        AUTH->>BE: Access Token 전달
        BE->>BE: Access Token 스토리지에 저장
        BE->>RESOURCE: 구글 사용자 프로필 요청
        Note over BE, RESOURCE: Requires Access Token
        RESOURCE->>RESOURCE: Access Token 검증
        RESOURCE->>BE: 구글 사용자 프로필 전달
        BE->>BE: 회원 데이터 생성 & 세션 생성
        BE-->>FE: Set Cookie - JSESSION
        BE->>FE: 302 Redirect to /complete
        FE->>John: 로그인 후 페이지로 이동
    end
```
## 용어 해설
### Actor
- John Burr: 브라우저를 통해 웹 애플리케이션을 조작하는 사용자. 존버는 승리한다
- React Web Client: 브라우저에서 동작하는 웹 애플리케이션
- Spring API Server: 회원 정보 및 비즈니스 도메인의 기능, 리소스 제공하는 API 서버
- Google Authorization Server: Google OAuth2 Provider 서버로서 Access Token 및 Refresh Token 발급 관장
- Google Resource Server: Google 리소스 서버로서 Google 서비스에서 제공하는 리소스 및 기능 API 제공

### Data
- Client ID: Google OAuth2 Provider를 사용하는 애플리케이션 등록 ID. **공개 데이터**
- Client Secret: Google OAuth2 Provider를 사용하는 애플리케이션에 발급된 비밀 키값. **비공개 데이터**
- Authorization Token: OAuth2 Access Token, Refresh Token 발급 요청에 필요한 **일회성 코드**
- Access Token: OAuth2 인가 사용자에 대해 생성된 기간 한정 토큰. Google Resource 요청시 필요
- Refresh Token: OAuth2 인가 사용자에 대해 생성된 기간 한정 토큰(Access Token보다 TTL 김). Access Token 만료시 재발급 요청을 위해 사용

## References

- [OAuth2 Guide](https://github.com/hy-22f-capstone-project-fifteenth-alive/Indoor-navigate-application/wiki/OAuth2-Guide)
- [Method: token | IAM Documentation | Google Cloud](https://cloud.google.com/iam/docs/reference/sts/rest/v1/TopLevel/token#response-body)