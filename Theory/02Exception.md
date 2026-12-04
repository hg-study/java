# Exception

- [예외 처리](#예외-처리)
- [자주 만나는 예외](#자주-만나는-예외)
- [catch 순서와 Exception](#catch-순서와-exception)
- [throw와 throws](#throw와-throws)

<br>

---

### 예외 처리

> 예외(Exception)는 실행 중에 생기는 오류이며, 처리하지 않으면 프로그램이 종료된다.

| 블록 | 실행 시점 |
| --- | --- |
| `try` | 예외가 날 수 있는 코드 |
| `catch` | 해당 예외가 났을 때 |
| `finally` | 예외와 상관없이 마지막에 |

<br>

```java
try {
    String str = null;
    str.toString();
} catch (NullPointerException e) {
    e.printStackTrace();    // 예외 종류, 메시지, 호출 경로 출력
} finally {
    System.out.println("항상 실행");
}
```

<br>

> 예외 객체의 `getCause()`는 원인, `getStackTrace()`는 호출 경로를 돌려주며 `printStackTrace()`는 둘을 함께 출력한다.

<br>

- 예제 코드: [NullPointerException](../JAVA03/src/Ch02Exception/C01NullPointer.java)
- 예제 코드: [ArrayIndexOutOfBoundsException과 finally](../JAVA03/src/Ch02Exception/C02ArrayIndexBounds.java)

---

### 자주 만나는 예외

| 예외 | 발생 상황 |
|---|---|
| `NullPointerException` | `null` 인 참조변수로 메서드나 필드를 사용 |
| `ArrayIndexOutOfBoundsException` | 배열 범위를 벗어난 인덱스 사용 |
| `ArithmeticException` | 정수를 0으로 나눔 |
| `ClassCastException` | 실제 객체와 맞지 않는 클래스로 다운캐스팅 |

<br>

- 예제 코드: [ArithmeticException](../JAVA03/src/Ch02Exception/C03ArithmeticDivide.java)
- 예제 코드: [ClassCastException](../JAVA03/src/Ch02Exception/C04ClassCast.java)

---

### catch 순서와 Exception

> `Exception`은 모든 예외의 상위 클래스라서 `catch (Exception e)`는 모든 예외를 받는다.

`catch`는 하나만 실행되므로 상위 예외는 맨 마지막에 쓴다.

<br>

```java
try { ... }
catch (NullPointerException e1) { ... }
catch (ArrayIndexOutOfBoundsException e2) { ... }
catch (Exception e3) { ... }        // 마지막에
```

<br>

- 예제 코드: [상위 예외로 처리](../JAVA03/src/Ch02Exception/C05ExceptionCatch.java)

---

### throw와 throws

> `throw`는 예외를 직접 발생시키고, `throws`는 예외 처리를 호출한 쪽에 넘긴다.

<br>

```java
void func() throws Exception {
    throw new ArithmeticException();
}
```

<br>

- 예제 코드: [throw와 throws](../JAVA03/src/Ch02Exception/C06ThrowThrows.java)

---

### Link
[Java 예외](https://docs.oracle.com/javase/tutorial/essential/exceptions/index.html)
