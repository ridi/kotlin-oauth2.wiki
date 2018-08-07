1. TokenManager 객체를 생성합니다.
```
   var tokenManager = TokenManager()
```

2. 개발 서버를 사용할 것이라면, `useDevMode`값을 `true`로 설정합니다. (기본값은 `false`입니다.)
```
   tokenManager.useDevMode = true
```

3. 로그인한 이후의 session 값을 설정합니다.
```
   tokenManager.sessionId = session값
```

4. 모바일 기기내에 토큰 파일을 저장할 위치를 설정합니다. (tokenFile) 
```
   tokenManager.tokenFile = File(저장할 위치)
```

5. clientId 값을 설정합니다.
```
   tokenManager.clientId = 전달받은 client Id
```

4,5 과정 생략시 라이브러리 내에서 `IllegalStateException`을 발생시킵니다.

6. 마지막으로, 토큰을 발급하기 위해서 `getAccessToken`을 호출합니다.
```
   tokenManager.getAccessToken(redirectUri)
```

+) 토큰을 암호화하여 저장하고 싶다면, tokenEncryptionKey 에 암호화 키를 설정해 줍니다.
```
   tokenManager.tokenEncryptionKey = "암호화 키값"
```