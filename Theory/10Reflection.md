# Reflection

- [리플렉션](#리플렉션)
- [클래스 정보 읽기](#클래스-정보-읽기)
- [객체 생성과 호출](#객체-생성과-호출)
- [어노테이션](#어노테이션)
- [사용자 정의 어노테이션](#사용자-정의-어노테이션)
- [어노테이션 값 주입](#어노테이션-값-주입)

<br>

---

### 리플렉션

> 리플렉션(Reflection)은 실행 중에 클래스, 필드, 메서드 정보를 읽고 호출하는 API다.

`java.lang.reflect` 패키지를 쓴다.

<br>

| 클래스 | 설명 |
|---|---|
| `Class` | 클래스의 메타데이터. 이름, 필드, 메서드, 생성자 정보를 얻음 |
| `Field` | 필드. 이름, 자료형, 접근 제어자를 얻고 값을 읽거나 바꿈 |
| `Method` | 메서드. 이름, 매개변수, 반환형을 얻고 호출(`invoke`)함 |
| `Constructor` | 생성자. 호출해 객체를 만듦(`newInstance`) |

<br>

프레임워크, 라이브러리, 테스트 도구에서 주로 쓴다. 일반 코드에서는 성능 때문에 잘 쓰지 않는다.

<br>

- 예제 코드: [리플렉션 개념](../JAVA03/src/Ch14Reflection/C00ReflectionInfo.java)

---

### 클래스 정보 읽기

> `Class.forName("클래스 이름")`으로 `Class` 객체를 얻고 `getDeclaredFields()`, `getDeclaredConstructors()`, `getDeclaredMethods()`로 목록을 읽는다.

<br>

```java
Class<?> clazz = Class.forName("java.lang.String");
for (Field field : clazz.getDeclaredFields()) System.out.println(field);
```

<br>

- 예제 코드: [리플렉션 기초](../JAVA03/src/Ch14Reflection/C01ReflectionBasic.java)

---

### 객체 생성과 호출

> 클래스 정보로 객체를 만들고 메서드와 필드에 접근한다.

| 대상 | 찾기 | 사용 |
| --- | --- | --- |
| 생성자 | `getConstructors()` | `newInstance(값...)` |
| 메서드 | `getDeclaredMethod(이름, 타입...)` | `invoke(객체, 값...)` |
| 필드 | `getDeclaredField(이름)` | `set(객체, 값)` |

`private` 필드는 `setAccessible(true)`를 먼저 호출한다.

<br>

```java
Class<?> clazz = Class.forName("Ch14Reflection.Simple");
Object ob = clazz.getConstructors()[0].newInstance("홍길동", 30, "대구");
Method setName = clazz.getDeclaredMethod("setName", String.class);
setName.invoke(ob, "티모");
```

<br>

- 예제 코드: [리플렉션으로 객체 만들기와 호출](../JAVA03/src/Ch14Reflection/C02ReflectionInvoke.java)

---

### 어노테이션

> 어노테이션(Annotation, `@`)은 컴파일러와 실행 환경이 읽는 표시다.

문법 검사, 코드 자동 생성, 실행 중 기능 수행(리플렉션)에 쓴다.

<br>

| 종류 | 어노테이션 |
|---|---|
| 표준 | `@Override`(오버라이딩), `@Deprecated`(사용하지 않을 대상), `@FunctionalInterface`, `@SuppressWarnings`(경고 숨김), `@SafeVarargs` |
| 메타 | `@Target`(적용 대상), `@Retention`(유지 기간), `@Documented`, `@Inherited`, `@Repeatable` |
| 사용자 정의 | `@interface` 로 직접 정의 |

<br>

- 예제 코드: [어노테이션 개념](../JAVA03/src/Ch19Annotation/C00AnnotationInfo.java)

---

### 사용자 정의 어노테이션

> `@interface`로 어노테이션을 만든다.

- 속성은 메서드 모양으로 선언하고 `default`로 기본값을 준다.
- `@Retention(RUNTIME)`이어야 실행 중에 읽힌다.
- `@Target`은 `TYPE`, `FIELD`, `METHOD` 중에서 정한다.
- `getAnnotation(어노테이션.class)`로 읽는다.

<br>

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.METHOD})
public @interface C01CustomAnnotation {
    String value() default "HELLO WORLD";
    int number() default 1;
}
```

<br>

- 예제 코드: [사용자 정의 어노테이션](../JAVA03/src/Ch19Annotation/C01CustomAnnotation.java)
- 예제 코드: [어노테이션 값 읽기](../JAVA03/src/Ch19Annotation/C01AnnotationRead.java)

---

### 어노테이션 값 주입

> 부모 생성자가 자식 클래스의 어노테이션 값을 읽어 `@C02BindFrom` 필드에 넣는 연습이다.

이름이 다르면 `BindFrom`의 값으로 연결하고, `int`와 `Integer`는 서로 넣을 수 있게 처리한다.

<br>

- 예제 코드: [주입용 어노테이션](../JAVA03/src/Ch19Annotation/C02CustomAnnotation.java)
- 예제 코드: [필드 연결 어노테이션](../JAVA03/src/Ch19Annotation/C02BindFrom.java)
- 예제 코드: [값 자동 주입 클래스](../JAVA03/src/Ch19Annotation/C02AnnotationInjected.java)
- 예제 코드: [어노테이션 주입 사용](../JAVA03/src/Ch19Annotation/C02AnnotationInject.java)

---

### Link
[Java Reflection](https://docs.oracle.com/javase/tutorial/reflect/index.html)
