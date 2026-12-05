# Lambda

- [람다식](#람다식)
- [함수형 인터페이스](#함수형-인터페이스)
- [메서드 참조](#메서드-참조)
- [클로저](#클로저)

<br>

---

### 람다식

> 람다식(Lambda)은 이름 없는 함수를 `(매개변수) -> { 실행문 }`으로 쓰는 문법이다.

매개변수가 하나면 괄호를, 실행문이 한 줄이면 중괄호를 생략한다.

<br>

```java
list.forEach((el) -> { System.out.println(el); });    // 기본 형태
list.forEach(el -> System.out.println(el));           // 괄호와 중괄호 생략
list.forEach(System.out::println);                    // 메서드 참조
list.sort((a, b) -> b.getAge() - a.getAge());         // 나이 내림차순 정렬
```

<br>

- 예제 코드: [람다식으로 정렬과 순회](../JAVA03/src/Ch16Lambda/C01LambdaSort.java)

---

### 함수형 인터페이스

> 함수형 인터페이스는 추상 메서드가 하나인 인터페이스이며 람다식으로 구현한다.

<br>

```java
interface Calculator { int calculate(int num1, int num2); }
Calculator add = (a, b) -> { return a + b; };
add.calculate(10, 20);      // 30
```

<br>

- 예제 코드: [함수형 인터페이스와 람다식](../JAVA03/src/Ch16Lambda/C02FunctionalInterface.java)
- 예제 코드: [계산기 함수형 인터페이스](../JAVA03/src/Ch16Lambda/C03Calculator.java)

---

### 메서드 참조

> 메서드 참조(`::`)는 메서드 하나만 호출하는 람다식을 `클래스::메서드`로 줄인 것이다.

<br>

| 종류 | 예 |
|---|---|
| 정적 메서드 | `Integer::parseInt` |
| 인스턴스 메서드 | `String::toUpperCase`, `System.out::println` |
| 생성자 | `ArrayList::new`, `Person::new` |

<br>

- 예제 코드: [메서드 참조](../JAVA03/src/Ch16Lambda/C04MethodReference.java)

---

### 클로저

> 클로저(Closure)는 람다식이 바깥 변수를 기억해 쓰는 것이다.

기억하는 지역 변수는 바뀌지 않아야 한다.

<br>

값을 바꾸려면 배열 요소, 인스턴스 변수, `static` 변수를 쓴다. 람다마다 배열을 따로 가지면 호출할 때마다 값이 늘어난다.

<br>

```java
private static TickBox makeTicker(int start) {
    int[] n = { start };        // 람다가 캡처해 들고 다닐 주머니
    return () -> n[0]++;        // 현재값을 돌려주고 1 증가
}
```

<br>

자바스크립트에서도 반환된 함수가 `count`를 기억해 호출할 때마다 1씩 늘린다.

<br>

- 예제 코드: [클로저 기초](../JAVA03/src/Ch16Lambda/C05ClosureCapture.java)
- 예제 코드: [가변 클로저](../JAVA03/src/Ch16Lambda/C06ClosureMutable.java)
- 예제 코드: [자바스크립트 클로저 카운터](../JAVA03/src/Ch16Lambda/C07ClosureCounter.html)

---

### Link
[Java Lambda](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)
