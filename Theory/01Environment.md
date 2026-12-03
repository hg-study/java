# Environment

- [문제 개요](#문제-개요)
- [JDK와 JDBC 드라이버](#jdk와-jdbc-드라이버)
- [MySQL 데이터베이스](#mysql-데이터베이스)
- [접속 정보 분리](#접속-정보-분리)
- [빌드와 실행](#빌드와-실행)

<br>

---

### 문제 개요

> 채팅 서버, 채팅 클라이언트, 도서 관리 화면을 만드는 네트워크 프로그래밍 실습 프로젝트다.

직접 구현하는 코드는 `src/`에 있고, Swing 화면과 런처는 `provided/`의 완성된 파일을 쓴다.

<br>

| 문제 | 내용 | 구현 위치 |
|---|---|---|
| 1. 개발환경 구축 | JDK, MySQL, JDBC 드라이버, GitHub 형상관리 | 결과물(스크린샷과 설명) |
| 2. 소켓 채팅 | `ServerSocket`과 `Thread`로 다중 접속 채팅 | `src/chat/` |
| 3. JDBC CRUD | `Book_tbl` 등록, 조회, 수정, 삭제 | `src/book/` |

<br>


<br>

---

### JDK와 JDBC 드라이버

> JDK 17 이상과 MySQL Connector/J를 준비한다.

- `java -version`, `javac -version`으로 설치를 확인한다.
- Connector/J(`mysql-connector-j-9.7.0.jar`)는 `lib/`에 있고 `.classpath`가 가리킨다.

<br>

<aside>

드라이버 다운로드 : https://dev.mysql.com/downloads/connector/j/ 에서 Platform Independent ZIP 을 받아 `mysql-connector-j-9.x.x.jar` 를 `lib/` 에 복사한다.

</aside>

<br>

- 예제 코드: [lib 폴더 안내](../EXAM/lib/README.md)
- 예제 코드: [MySQL 드라이버 jar](../EXAM/lib/mysql-connector-j-9.7.0.jar)

---

### MySQL 데이터베이스

> `db/schema.sql`을 실행하면 `BookDB`, `dbconn` 계정, 테이블 6개(회원, 분류, 도서, 대여, 예약, 부록)와 예제 데이터가 만들어진다.

계정 비밀번호는 `YOUR_PASSWORD`를 본인 값으로 바꿔 실행한다.

<br>

```sql
CREATE DATABASE BookDB DEFAULT CHARACTER SET utf8mb4;
CREATE USER 'dbconn'@'%' IDENTIFIED BY 'YOUR_PASSWORD';
GRANT ALL PRIVILEGES ON BookDB.* TO 'dbconn'@'%';
```

<br>

```cmd
mysql -uroot -p < db\schema.sql
```

<br>

- 예제 코드: [스키마 SQL](../EXAM/db/schema.sql)

---

### 접속 정보 분리

> 접속 정보는 `config/db.properties`에 따로 둔다.

- `db.properties.sample`을 복사해 `db.properties`를 만들고 값을 고친다.
- `db.properties`는 `.gitignore`에 등록한다.
- MySQL 8 접속 URL에는 `allowPublicKeyRetrieval=true`를 붙인다.

<br>

```properties
db.driver=com.mysql.cj.jdbc.Driver
db.url=jdbc:mysql://localhost:3306/BookDB?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Seoul&characterEncoding=UTF-8
db.user=dbconn
db.password=YOUR_PASSWORD
```

<br>

- 예제 코드: [접속 정보 템플릿](../EXAM/config/db.properties.sample)

---

### 빌드와 실행

> `build.bat`이 `src`와 `provided`를 컴파일해 `bin/`에 만든다.

서버, 채팅 클라이언트, 도서 관리 화면, 런처는 각각의 배치 파일로 실행한다.

<br>

| 파일 | 실행 대상 |
|---|---|
| `build.bat` | 전체 컴파일 |
| `run-server.bat` | 채팅 서버 |
| `run-chat.bat` | 채팅 클라이언트 화면 |
| `run-book.bat` | 도서 관리 화면 |
| `run-menu.bat` | 두 화면을 고르는 메뉴 |

<br>

- 예제 코드: [빌드](../EXAM/build.bat)
- 예제 코드: [서버 실행](../EXAM/run-server.bat)
- 예제 코드: [채팅 클라이언트 실행](../EXAM/run-chat.bat)
- 예제 코드: [도서 관리 실행](../EXAM/run-book.bat)
- 예제 코드: [메뉴 실행](../EXAM/run-menu.bat)
- 예제 코드: [메뉴(런처)](../EXAM/provided/launcher/Main.java)

---

### Link
[MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/)
