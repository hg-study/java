# Generic

- [제네릭](#제네릭)
- [타입 제한](#타입-제한)
- [제네릭 메서드](#제네릭-메서드)
- [제네릭과 리플렉션 Repository](#제네릭과-리플렉션-repository)
- [와일드카드와 연습 문제](#와일드카드와-연습-문제)

<br>

---

### 제네릭

> 제네릭(Generics)은 자료형을 사용할 때 지정하는 문법이다.

`<T>`처럼 타입 매개변수를 선언하며 쉼표로 여러 개 둘 수 있다. 형변환 없이 타입이 안전하다.

<br>

```java
class PopCorn<T> {
    private T flavor;
    PopCorn(T flavor) { this.flavor = flavor; }
}
PopCorn<Caramel> ob = new PopCorn<Caramel>(new Caramel());
```

<br>

- 예제 코드: [제네릭 클래스](../JAVA03/src/Ch03Generic/C02GenericPopcorn.java)
- 예제 코드: [타입 매개변수 2개](../JAVA03/src/Ch03Generic/C03GenericCouple.java)

---

### 타입 제한

> `<T extends 상위클래스>`는 `T`를 상위 클래스와 그 하위 클래스로 제한한다.

그 밖의 클래스를 넣으면 컴파일 에러가 난다.

<br>

```java
class Bun<T extends BunFilling> { ... }
Bun<RedBean> ok = new Bun<RedBean>(new RedBean());
// Bun<MintChoco> 는 BunFilling 을 상속하지 않아 에러
```

<br>

- 예제 코드: [타입 제한](../JAVA03/src/Ch03Generic/C01GenericBound.java)

---

### 제네릭 메서드

> 제네릭 메서드는 반환형 앞에 `<T>`를 선언해 메서드 단위로 타입을 정한다.

<br>

```java
public static <T extends Animal> void printGeneric(T[] arr) {
    for (T el : arr) System.out.println(el);
}
```

<br>

- 예제 코드: [제네릭 메서드](../JAVA03/src/Ch03Generic/C04GenericMethod.java)

---

### 제네릭과 리플렉션 Repository

> 리플렉션으로 엔티티 클래스의 필드를 읽어 테이블을 만드는 Repository 연습이다.

`Class.forName`으로 클래스를 얻고 `getDeclaredFields()`로 필드 이름과 자료형을 읽어 CREATE 문을 만든다. 엔티티 클래스는 테이블 한 줄에 해당한다.

<br>

- 예제 코드: [리플렉션으로 필드 읽기](../JAVA03/src/Ch03Generic/C05Reflection.java)
- 예제 코드: [제네릭 Repository](../JAVA03/src/Ch03Generic/C05GenericRepository.java)
- 예제 코드: [Repository 사용](../JAVA03/src/Ch03Generic/C05RepositoryMain.java)

---

### 와일드카드와 연습 문제

> `?`는 모든 타입을 뜻하는 와일드카드다.

- 타입 인자가 다르면 대입할 수 없다(`Box<Object> b = new Box<String>()`은 에러).
- `? extends T`는 T와 하위 타입만 받는다.
- 와일드카드로는 객체를 만들 수 없다.

<br>

두 리스트를 합치는 메서드는 `<T extends Product> ArrayList<T> merge(ArrayList<? extends T>, ArrayList<? extends T>)` 형태로 만든다.

<br>

- 예제 코드: [제네릭 연습 문제](../JAVA03/src/Ch03Generic/C06GenericQuiz.java)

---

### Link
[Java Generics](https://docs.oracle.com/javase/tutorial/java/generics/index.html)
