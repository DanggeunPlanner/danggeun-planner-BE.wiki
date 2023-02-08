## 에러발생
SSE 구독중 1분동안 연결유지를 하다가 연결이 끊기는 에러 발생.

`INCOMPLETE_CHUNKED_ENCODING` 에러 확인.
![화면 캡처 2023-02-01 020224](https://user-images.githubusercontent.com/110963294/216748864-1fceb195-ceee-4abe-8571-bf85ba490302.png)


## 해결

Nginx 사용 시 서버 설정이 필요함. 
Nginx는 기본적으로 Upstream 요청시에 HTTP/1.0버전을 사용함.
HTTP/1.1은 지속연결이 기본이기 때문에 헤더를 따로 설정해줄 필요가 없지만, Nginx에서 백엔드 WAS로 요청을 보낼때에는 
HTTP/1.0을 사용하고 `Connection: close` 헤더를 사용하게 됨.

`Connection: close`형태로 요청을 하더라도 HTTP 1.1에서는 본문내용을 chunked encoding형식으로 표시함. 따라서 발생하는 오류임을 확인.

### Nginx 설정 파일에 다음과 같은 코드 추가.

* `proxy_http_version 1.1;`
* `proxy_set_header Upgrade $http_upgrade;`
* `proxy_set_header Connection '';`
* `proxy_buffering off;`
* `proxy_cache off;`
* `chunked_transfer_encoding off;`


**/etc/nginx/conf.d/??.conf전체 설정**

![에러해결](https://user-images.githubusercontent.com/110963294/216748860-0d4c291a-4c0e-4ac6-a7b1-0366b08bde42.png)

---
### Controller에서 HTTP 헤더 값 조작 
nginx 서버 설정을 해도 연결유지가 안된다면, SSE를 사용하여 구독하는 Controller에 아래 코드를 추가하여 HTTP 헤더의 값을 조작.

**여기서 `response`는 `HttpServletResponse`를 매개변수로 받는다.**
* `response.setHeader("Connection", "keep-alive");`
* `response.setHeader("Cache-Control", "no-cache");`
* `response.setHeader("X-Accel-Buffering", "no");`

**NotificationController 전체코드**
![에러](https://user-images.githubusercontent.com/110963294/216748848-09f1921e-ad5c-4e19-9e43-e75a316a3726.png)

---
**더 자세한 설명은 [[BE] Server-sent events(SSE)를 이용하여 실시간 알림 구현하기](https://danggeunplanner.tistory.com/entry/BE-Server-sent-eventsSSE%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%98%EC%97%AC-%EC%8B%A4%EC%8B%9C%EA%B0%84-%EC%95%8C%EB%A6%BC-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)를 참고해주세요.**
