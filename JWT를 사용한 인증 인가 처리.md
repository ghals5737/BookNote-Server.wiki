## JWT를 사용한 인증 인가 처리

- ### Access Token과 Refresh Token

  **Access Token**

  - 사용자가 매번 로그인하지 않고도 클라이언트가 인증된 상태로 서버에 접근할 수 있도록 함
  - 서버로 요청을 보낼 때, 클라이언트는 **HttpOnly** 속성을 가진 쿠키에 **Access Token**을 포함하여 전송
  - 유효 기간은 1시간으로 설정하여 유출 시에도 악용할 수 있는 시간을 제한

  **Refresh Token**

  - **Access Token**이 만료되었을 때, 재로그인 없이 새로운 **Access Token**을 발급받는 데 사용
  - 유효 기간은 1주일로 설정, **Access Token**보다 훨씬 긴 기간으로 설정
  - 만료된 **Refresh Token**은 재로그인이 필요

  ### 인증 절차

  #### 1. **사용자 로그인**

  - 클라이언트에서 사용자의 로그인 정보를 서버로 전송

  #### 2. **서버에서 사용자 인증**

  - 입력된 이메일로 사용자를 조회
  - 사용자가 없으면 새로운 사용자를 생성

  #### 3. **Access Token과 Refresh Token 발급**

  - **Access Token**은 짧은 유효 기간을 가지며, 인증된 사용자가 서버 자원에 접근할 수 있도록 인증 역할을 함
  - **Refresh Token**은 더 긴 유효 기간을 가지며, **Access Token**이 만료되었을 때 이를 갱신하는 데 사용
  - 발급된 **Access Token**과 **Refresh Token**을 클라이언트에게 반환

  #### 4. **클라이언트에서 토큰 저장**

  - 클라이언트는 **Access Token**과 **Refresh Token**을 **HttpOnly** 속성을 가진 쿠키에 저장하여 보안성을 높임

  #### 5. **API 요청 시 토큰 인증**

  - 클라이언트가 서버와 통신할 때 **Access Token**을 **HttpOnly** 쿠키에 포함하여 전송
  - 서버는 요청이 들어올 때마다 **Access Token**을 확인하여 인증 여부를 판단
  - 클라이언트와 서버 간 통신 시 **credentials** 옵션을 `true`로 설정하여 **HttpOnly** 쿠키를 사용할 수 있도록 함

  #### 6. **서버에서 토큰 유효성 검증**

  - 서버의 **filter**를 통해 요청마다 **Access Token**의 유효성을 검증
  - **Access Token**이 유효하고 만료되지 않았다면 요청을 처리
  - 만료되었거나 유효하지 않은 **Access Token**인 경우, 서버는 401 Unauthorized 응답을 반환

  #### 7. **토큰 만료 시 재발급**

  - **Access Token**이 만료되면 클라이언트는 **Refresh Token**을 사용해 서버에 새로운 **Access Token** 발급을 요청
  - 서버는 **Access Token**과 **Refresh Token**의 유효성을 확인한 후, 유효하면 새로운 **Access Token**과 **Refresh Token**을 발급





