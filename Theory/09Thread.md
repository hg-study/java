# Thread

- [스레드](#스레드)
- [스레드 만들기](#스레드-만들기)
- [스레드 제어](#스레드-제어)
- [동기화](#동기화)

<br>

---

### 스레드

> 스레드(Thread)는 프로그램 안의 실행 흐름 하나다.

`main`은 메인 스레드에서 실행되며, 작업을 동시에 하려면 스레드를 나눈다.

<br>

> `Thread.sleep(ms)`는 현재 스레드를 잠시 멈춘다. 멈춘 동안 `interrupt()`되면 `InterruptedException`이 난다.

<br>

- 예제 코드: [스레드 없이 순차 실행](../JAVA03/src/Ch10Thread/C01ThreadSequential.java)

---

### 스레드 만들기

> 스레드는 `Runnable`을 구현해 `new Thread(객체)`로 감싸거나, `Thread`를 상속해 `run()`을 재정의해 만든다.

`start()`를 호출하면 새 스레드에서 `run()`이 실행된다.

<br>

```java
Thread th1 = new Thread(new C02WorkerA());   // Runnable 구현 객체
th1.start();

new Thread() {                               // Thread 상속
    @Override
    public void run() { ... }
}.start();
```

<br>

<span style="color:brown">`run()`을 직접 호출하면 새 스레드가 아니라 메인 스레드에서 실행된다. 반드시 `start()`를 호출한다.</span>

<br>

- 예제 코드: [스레드 나누기](../JAVA03/src/Ch10Thread/C02ThreadSplit.java)
- 예제 코드: [작업 A](../JAVA03/src/Ch10Thread/C02WorkerA.java)
- 예제 코드: [작업 B](../JAVA03/src/Ch10Thread/C02WorkerB.java)

---

### 스레드 제어

> 시작 버튼에서 스레드를 시작하고 중지 버튼에서 `interrupt()`로 반복을 끝낸다.

스레드를 필드에 보관해 중복 실행을 막고, 중지하면 `null`로 비운다. `join()`은 스레드가 끝날 때까지 기다린다.

<br>

- 예제 코드: [스레드와 Swing](../JAVA03/src/Ch10Thread/C03ThreadSwing.java)
- 예제 코드: [작업 A (Swing)](../JAVA03/src/Ch10Thread/C03WorkerA.java)
- 예제 코드: [작업 B (Swing)](../JAVA03/src/Ch10Thread/C03WorkerB.java)

---

### 동기화

> 경쟁 상태(Race Condition)는 여러 스레드가 같은 변수를 동시에 바꿔 값이 덮어써지는 현상이다.

스레드 4개가 100000번씩 늘리면 400000보다 작게 나온다.

<br>

> 동기화(`synchronized`)는 임계 영역에 한 번에 한 스레드만 들어가게 한다.

`wait(ms)`는 락을 놓고 대기하고 `notifyAll()`은 대기 중인 스레드를 깨운다.

<br>

```java
synchronized (Lock) {
    counter++;
    Lock.notifyAll();
    Lock.wait(5);
}
```

<br>

- 예제 코드: [스레드 경쟁 상태 문제](../JAVA03/src/Ch10Thread/C04ThreadRace.java)
- 예제 코드: [스레드 동기화](../JAVA03/src/Ch10Thread/C05ThreadSync.java)

---

### Link
[Java Concurrency](https://docs.oracle.com/javase/tutorial/essential/concurrency/index.html)
