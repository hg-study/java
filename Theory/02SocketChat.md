# Socket Chat

- [요구사항](#요구사항)
- [서버](#서버)
- [클라이언트 핸들러](#클라이언트-핸들러)
- [클라이언트](#클라이언트)
- [시연](#시연)

<br>

---

### 요구사항

> 여러 명이 동시에 접속해 대화하는 채팅 시스템이다.

- 서버는 `ServerSocket(9999)`에서 `accept()`를 반복하고, 접속마다 `Thread`로 처리해 메시지를 모두에게 보낸다(브로드캐스트).
- 클라이언트는 `Socket`으로 접속해 Swing 채팅창에서 보내고 받는다.
- 예외는 `try - catch - finally`와 `close()`로 처리한다.

<br>

| 체크리스트 | 구현 위치 |
|---|---|
| ServerSocket bind와 accept | `ChatServer` |
| Socket connect와 I/O 스트림 | `ChatClient` |
| Thread 다중 접속 | `ChatHandler` |
| broadcast 송신 | `ChatServer.broadcast()`, `ChatHandler.send()` |
| try - catch - finally와 close | `chat` 패키지 전체 |

<br>

---

### 서버

> `ChatServer`는 접속을 받아 `ChatHandler` 스레드로 넘긴다.

- 받은 `Socket`을 `ChatHandler`로 감싸 접속자 목록(`clients`)에 넣고 스레드를 시작한다.
- 접속자 목록은 `Collections.synchronizedSet`으로 만든다.
- `broadcast()`는 `synchronized (clients)` 안에서 각 핸들러의 `send()`를 호출한다.

<br>

```java
ServerSocket server = new ServerSocket(PORT);
while (true) {
    Socket client = server.accept();
    ChatHandler handler = new ChatHandler(client);
    clients.add(handler);
    new Thread(handler).start();
}
```

<br>

- 예제 코드: [채팅 서버](../EXAM/src/chat/ChatServer.java)

---

### 클라이언트 핸들러

> `ChatHandler`는 클라이언트 한 명을 맡는 스레드다.

- 입출력은 `BufferedReader`와 `PrintWriter`로 감싸고 UTF-8, `autoFlush`를 지정한다.
- 첫 줄은 닉네임으로 받아 입장을 알리고, 이후 줄은 `닉네임 : 내용`으로 보낸다.
- `finally`에서 목록에서 빼고 자원을 닫은 뒤 퇴장을 알린다.

<br>

- 예제 코드: [채팅 핸들러](../EXAM/src/chat/ChatHandler.java)

---

### 클라이언트

> `ChatClient`는 서버에 접속해 메시지를 보내고 받는다.

- `connect(host, port, nickname)`에서 접속해 닉네임을 보내고 수신 전용 데몬 스레드를 시작한다.
- 받은 줄은 `Consumer<String>`으로 화면에 넘긴다.
- 끊을 때는 `socket`을 먼저 닫아야 수신 스레드의 `readLine`이 풀린다.

<br>

<span style="color:brown">화면 코드(`ChatClientUI`)는 제공된 파일이라 수정하지 않는다. `ChatClient`의 `connect`, `send`, `disconnect`, `isConnected` 시그니처를 그대로 유지해야 한다.</span>

<br>

- 예제 코드: [채팅 클라이언트](../EXAM/src/chat/ChatClient.java)
- 예제 코드: [채팅 클라이언트 화면 (제공)](../EXAM/provided/chat/ChatClientUI.java)

---

### 시연

> 서버를 켜고 채팅 화면 두 개를 다른 닉네임으로 접속하면 입장 알림, 대화, 퇴장 알림이 양쪽에 나타난다.

<br>

---

### Link
[Java Sockets](https://docs.oracle.com/javase/tutorial/networking/sockets/index.html)
