# token 인증, 인가 flow

![login process](https://github.com/f-lab-edu/travel-board/assets/102657974/477a2f3a-b444-4e02-894a-cd37a6b7fb00)

1. 사용자 로그인 및 token 발급
   1. client -> proxy server: 사용자가 이메일과 비밀번호로 로그인 요청을 보냅니다.
   2. proxy server -> server: proxy server는 로그인 정보를 server로 전달합니다.
   3. server: server는 사용자의 인증 정보를 확인한 후, access token(AT)과 refresh token(RT)을 발급합니다. refresh token은 사용자 DB에 업데이트 합니다.
   4. server -> proxy server: server는 발급된 AT와 RT를 proxy server에 반환합니다.
   5. proxy server -> client: proxy server는 AT와 RT를 쿠키로 설정하여 client에 전달합니다.
2. access token 인가
   1. client -> proxy server: client는 쿠키에 저장된 AT와 RT를 이용하여 요청을 보냅니다.
   2. proxy server -> server: proxy server는 AT를 Authorization 헤더에 포함시켜 server에 인증 요청을 보냅니다.
   3. server: server는 AT를 검증하여 유효성을 확인합니다.
   4. server -> proxy server: server는 요청에 대한 응답을 proxy server에 반환합니다.
   5. proxy server -> client: proxy server는 server로부터 받은 응답을 AT, RT와 함께 client에 반환합니다.
3. refresh token을 이용한 access token 갱신
   1. proxy server -> server: proxy server는 RT를 server에 전달하여 새로운 AT를 요청합니다.
   2. server: server는 RT의 유효성을 확인하고, 유효한 경우 새로운 AT를 발급합니다.