## Spring Security Flow

<img src = "https://github.com/labg-3idiots/3idiots-openapi/assets/75151693/606b95cf-86d8-4dee-afa5-f7eeb606d050" width="50%">
<img src = "https://github.com/labg-3idiots/3idiots-openapi/assets/75151693/11be6224-5c6d-40a5-9188-f029c2b33ed4" width="50%">

### 1️⃣ 사용자 자격 증명 입력 & 검사

- 사용자가 폼에 아이디, 패스워드를 입력하면 `HTTPServletRequest`에 아이디, 비밀번호 정보가 전달됨. 이때 `AuthenticationFilter`가 넘어온 요청을 가로채 아이디와 비밀번호의 유효성 검사를 실시

### 2️⃣ UsernamePasswordAuthenticationToken

- 유효성 검사 후 실제 구현체인 `UsernamePasswordAuthenticationToken` 을 반환

### 3️⃣ Authentication Manager ( 인증 관리자 )

- `UsernamePasswordAuthenticationToken`을 `AuthenticationManager`로 전달
- Authentication Manager가 인증 프로세스를 관리하며, Authentication Provider( 인증 제공자 )로 요청을 전달

### 4️⃣ Authentication Provider ( 인증 제공자 )

- `UsernamePasswordAuthenticationToken` 를 `AuthenticationProvider`로 전달
- `Authentication Provider` 구현체( CustomAuthentication Provider ) 에서 요청 동작 수행

### 5️⃣ UserDetailsService

- 사용자 아이디를 `UserDetailsService`로 전달
- `UserDetailsService`는 사용자 아이디로 찾은 사용자 정보를 `UserDetails` 객체로 만들어 `AuthenticationProvider`로 전달
- `UserDetailsService`는 `interface` 이므로 구현 필요

### 6️⃣ UserDetails

- DB에 있는 사용자 정보를 UserDetails객체에 담음

### 7️⃣ 정보 비교 후 인증 처리 진행

- 사용자 입력 정보와 UserDetails의 정보를 비교해 실제 인증 처리 진행

### 8️⃣ SecurityContextHolder

- ~10까지 인증이 완료되면, SecurityContextHolder에 인증된 사용자의 세부 정보 저장
- 자세히는 아래 그림과 같이 Authentication 객체에 UserDetails가 저장됨
- 인증 성공 여부에 따라 성공 시 `AuthenticationSuccessHandler`, 실패 시 `AuthenticationFailureHandler` 실행


![security3](https://github.com/labg-3idiots/3idiots-openapi/assets/75151693/978e192e-c651-4968-9690-062b43ff8d63)
출처 : 스프링 공식문서