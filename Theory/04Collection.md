# Collection

- [컬렉션 프레임워크](#컬렉션-프레임워크)
- [List 계열](#list-계열)
- [Set 계열](#set-계열)
- [Map](#map)
- [Properties](#properties)

<br>

---

### 컬렉션 프레임워크

> 컬렉션 프레임워크는 데이터를 저장하고 검색, 삭제, 정렬하는 `java.util`의 자료구조 모음이다.

크게 List, Set, Map이 있고, 변수를 인터페이스 타입으로 선언하면 구현 클래스를 바꾸기 쉽다.

<br>

---

### List 계열

> List는 순서가 있고 중복을 허용하며 인덱스로 접근한다.

<br>

| 클래스 | 내부 구조 | 특징 |
|---|---|---|
| `ArrayList` | 배열 | 조회가 빠르고 중간 삽입과 삭제는 느림 |
| `LinkedList` | 연결 리스트 | 중간 삽입과 삭제가 빠르고 조회는 느림 |
| `Vector` | 배열 | 동기화되어 멀티스레드에 안전하지만 조금 느림 |
| `Stack` | Vector 기반 | LIFO(후입선출). `push`로 쌓고 `pop`으로 꺼냄 |

<br>

```java
List<String> list = new ArrayList<>();
list.add("JAVA");                   // 추가
list.get(0);                        // 인덱스로 조회
list.indexOf("JAVA");               // 값으로 위치 조회(없으면 -1)
list.remove(0);                     // 인덱스로 삭제
list.remove("JAVA");                // 값으로 삭제
list.forEach(System.out::println);  // 전체 출력(메서드 참조)
list.clear();                       // 전체 삭제
```

<br>

| 구분 | 삽입, 삭제 | 조회 |
| --- | --- | --- |
| ArrayList | 느림(뒤 요소를 밀어야 함) | 빠름 |
| LinkedList | 빠름(연결만 바꿈) | 느림 |

Stack은 뒤로 가기, 실행 취소, 메서드 호출에 쓰인다.

<br>

- 예제 코드: [ArrayList](../JAVA03/src/Ch04Collection/C01ListArrayList.java)
- 예제 코드: [LinkedList](../JAVA03/src/Ch04Collection/C02ListLinkedList.java)

---

### Set 계열

> Set은 순서가 없고 중복을 허용하지 않는다.

인덱스가 없어 Iterator나 향상된 `for`로 순회한다.

<br>

| 클래스 | 순서 | 특징 |
|---|---|---|
| `HashSet` | 없음 | 추가, 삭제, 중복 확인이 가장 빠름 |
| `LinkedHashSet` | 입력 순서 유지 | HashSet에 연결 정보를 추가해 약간 느림 |
| `TreeSet` | 자동 정렬 | 이진 탐색 트리 기반. 넣을 때마다 정렬 위치를 찾아 가장 느림 |

<br>

```java
Set<String> set = new HashSet<>();
set.add("JAVA");
set.add("JAVA");        // 중복이라 저장되지 않음
for (String el : set) System.out.println(el);
```

<br>

> Iterator는 요소를 차례로 꺼내는 반복자다.

`hasNext()`로 남은 요소를 확인하고 `next()`로 꺼낸다.

<br>

필드 값이 같은 객체를 중복으로 보려면 `hashCode`와 `equals`를 재정의한다. 로또 번호는 Set의 크기가 6이 될 때까지 난수를 넣어 뽑는다.

<br>

- 예제 코드: [HashSet](../JAVA03/src/Ch04Collection/C03SetHashSet.java)
- 예제 코드: [로또 번호 문제](../JAVA03/src/Ch04Collection/C04LottoSet.java)
- 예제 코드: [객체를 담는 Set](../JAVA03/src/Ch04Collection/C05SetObject.java)

---

### Map

> Map은 키(Key)와 값(Value)을 쌍으로 저장한다.

키는 중복되지 않고, 같은 키로 `put`하면 값을 덮어쓴다. `keySet()`으로 키를 얻어 `get(키)`로 꺼낸다.

<br>

```java
Map<String, Integer> map = new HashMap<>();
map.put("aaa", 1111);
map.get("aaa");
map.remove("aaa");
for (String key : map.keySet()) System.out.println(key + map.get(key));
```

<br>

값의 자료형을 `Object`로 두면 여러 종류를 한 Map에 담을 수 있고, 꺼낼 때 `instanceof`로 확인한다.

<br>

- 예제 코드: [HashMap](../JAVA03/src/Ch04Collection/C06MapHashMap.java)
- 예제 코드: [Map으로 값 주고받기](../JAVA03/src/Ch04Collection/C07MapParams.java)

---

### Properties

> Properties는 `키=값` 설정 파일을 읽고 쓰는 Map 계열 클래스다.

`load()`로 읽고 `getProperty(키)`로 꺼낸다. DB 접속 정보를 파일로 분리할 때 쓰며 스프링의 `application.properties`와 같은 방식이다.

<br>

<span style="color:brown">`application.properties`의 `password`는 본인 값으로 바꿔서 사용한다. 실제 비밀번호는 저장소에 올리지 않는다.</span>

<br>

- 예제 코드: [Properties](../JAVA03/src/Ch04Collection/C08Properties.java)
- 예제 코드: [설정 파일](../JAVA03/src/Ch04Collection/application.properties)

---

### Link
[Java Collections](https://docs.oracle.com/javase/tutorial/collections/index.html)
