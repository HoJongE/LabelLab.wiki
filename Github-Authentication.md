### Github 를 활용한 Firebase Sign In

- oAuth 방식을 이용
- github 에 token 요청 후 redirect url 로 token 을 요청 -> 해당 token 을 가지고 accessToken 을 요청하면 response 로 API 요청에 사용 가능한 accessToken 을 반환



### 조사중
- mac App 으로 redirect 해서 auth Code 를 얻어오는게 가능한 작업인지 조사중 -> URL Scheme 으로 mac app 이동 후 access code 얻어오기 성공 
- GithubAuthProvider 와 access Token 을 활용해 Firebase Auth Sign In 이 가능한지 테스트 해봐야함