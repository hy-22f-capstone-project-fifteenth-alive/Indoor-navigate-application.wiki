# OAuth2 Guide

## 전제조건

우리 애플리케이션의 OAuth 2.0 인증 프로세스를 정립하기에 앞서 설계 방식 선정에 고려할 사항을 나열하였다.

- 웹 서비스는 리액트 기반 Single Page Application + 스프링 프레임워크 기반 RESTful API로 구성한다.
- 웹 클라이언트에서의 라우팅은 React 웹 애플리케이션이 주관한다.
- 스프링 애플리케이션은 API Resource 서버로서만 기능한다.
- (스프링 애플리케이션 서버는 Stateless하게 구성한다.)

## OAuth 2.0 Authorization Type의 비교

### Authorization Code Grant: 권한 부여 코드 방식

- 권한 부여 승인을 위해 Authorization Code를 전달하는 방식. response_type=**code** (Login Provider에서 URL로 Authorization Code 넘김)
- Q. Authorization Code는 언제까지 유효한가? 클라이언트는 Authorization Code를 저장, 관리해야 하나?
    
    Authorization Code는 Key(Access Token)을 얻기 위해 사용되는 일회용 태그값이다. OAuth Provider에 의해 
    
- Q. 왜 구태여 Authorization Code 보낸 후 해당 값 다시 받아 Access Token 생성해주나?
- Q. Authorization Code는 외부에 노출되도 되나?
- 클라이언트는 수신한 Authorization Code를 Authorization Server에 넘겨 Access Token 얻어옴
- 클라이언트는 응답 데이터로 얻어온 Access Token을 활용해 Resource Server에 보호된 자원 요청

<aside>
🤔 Access Token은 어떤 데이터 가지고 있나? Access Token은 사용자가 식별 가능한가(식별 가능해도 되는가)? Access Token은 사용자가 편집할 수 있는가? 편집해도 되는가?

</aside>

<aside>
🤔 Access Token(& Refresh Token)은 클라이언트가 어떻게 저장, 관리해야 하나?

</aside>

<aside>
🤔 Access Token을 제3자가 취득할 수 있을까? 취득하면 문제가 될까?

</aside>

- 타사의 클라이언트에게 자사의 보호된 자원을 공유하기 위한 인증에 사용
- Refresh Token 사용 가능

### Implicit Grant: 암묵적 승인 방식

- Authorization Code 발급 및 검증 과정 없이 바로 Access Token을 던짐. response_type=**token** (URL로 Access Token 넘김)
- 자격증명을 안전하게 저장하기 어려운 클라이언트(ex. JS 기반 웹 클라이언트)에 최적화된 방식
- Refresh Token 사용 어려움

<aside>
🤔 왜 Refresh Token 사용할 수 없지?

</aside>

- 보통 Access Token의 만료 기간 짧게 관리함

### Resource Owner Password Credentials Grant: 자원 소유자 자격증명 승인 방식

- 자사 서비스에서 제공하는 애플리케이션에 사용하는 인증 방식. 권한 서버, 리소스 서버, 클라이언트 모두 같은 자사 시스템에 속하는 경우에 사용
- 로그인 페이지 관리 주체가 클라이언트 애플리케이션임. ID/PW 웹 클라이언트에서 직접 받아 Authorization Server에 전달해 Access Token 요청함
- Refresh Token 사용 가능

### Client Credentials Grant: 클라이언트 자격증명 승인 방식

- 클라이언트의 자격증명만으로 Access Token 얻어오는 방식

## 서비스 구조별 분류

OAuth 2.0에서 클라이언트는 신뢰 레벨에 따라 두 그룹으로 분류된다.

[https://oauth.net/2/client-types/](https://oauth.net/2/client-types/)

### Confidential clients

자격 증명(ClientID, secret) 정보를 안전하게 보관할 수 있는 클라이언트

보통의 웹클라이언트, 서버, 데이터베이스를 갖춘 3-Tier Application이 Confidential clients에 해당한다.

Authorization Code Flow에서 클라이언트 앱과 인증 서버간 교환 과정에서 외부로 노출되면 안되는 Client Secret이 오고 가야 하기 때문에 안전한 백엔드 서버를 갖추고 있어야 한다.

[https://auth0.com/docs/get-started/authentication-and-authorization-flow/authorization-code-flow](https://auth0.com/docs/get-started/authentication-and-authorization-flow/authorization-code-flow)

### Public clients

Single Page Application 등 서버사이드가 존재하지 않는 애플리케이션

사용자에게 노출되면 안되는 Client Secret을 안전하게 관리할 곳이 없음.

## 서비스 구조별 OAuth 2.0 워크플로우

앞서 네 가지 OAuth 2.0 Authorization Type을 살펴보았다. 이번에는 OAuth 2.0에서 정의하는 클라이언트 그룹별로 각각 한 가지 방식의 Authorization Type을 활용하여 인가하는 워크플로우를 살펴보자.

### Server-Side Workflow for Confidential Clients

- **Authorization Code Grant 타입**을 사용한다.
- 클라이언트가 클라이언트 자격증명을 안전하게 다룰 수 있다는 전제 하에 동작한다.
- Access Token을 안전하게 보호하기 위해 **브라우저에 전달되지 않는다.**

### Client-Side Workflow for Public Clients

- **Implicit Grant 타입**을 사용한다.
- Access Token이 브라우저로 바로 전송되기 때문에 위험을 최소화하기 위해 Access Token의 Lifetime을 짧게 세팅한다.

## References