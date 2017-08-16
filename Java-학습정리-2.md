## 6. Runnable vs Callable
### 1. 기능소개
Runnable과 Callable은 스레드를 관리하기 위해 Java가 지원하는 인터페이스이다. 이들은 특별한 기능을 담고있는 클래스가 아닌 그저 인터페이스이다. 즉, 이들을 사용함에 있어서 중요한 것은 어떠한 용도일때 이 인터페이스들을 사용하느냐인 그 **상황**이 중요한 것이다.
```
<Runnable>
public interface Runnable {
    public void run();
}
```
Runnable 인터페이스는 자바 플랫폼 초기부터 사용되어 왔다. 이 인터페이스를 사용하면 완료할 작업을 스레드별로 정의할 수 있다. 대부분의 사용자들이 이미 알고 있듯이 이 인터페이스는 run() 이라는 단일 메서드를 사용하는데, 이 메서드는 인수를 허용하지 않고 값을 반환하지 않으며 확인된 어떤 예외도 반환할 수 없습니다. 
```
<Callable>
public interface Callable<V> {
    V call() throws Exception;
}
```
Callable은 run() 메서드를 사용하는 대신 Callable 인터페이스는 call() 메서드를 제공하며 이 메서드는 Object를 반환하거나, 보다 구체적으로 generic화된 형식에 사용된 유형을 반환한다.
### 2. 사용 예시
Runnable은 다음과 같이 사용할 수 있다. 
```
    Runnable runnable = ...;
    Thread t = new Thread(runnable);
    t.start();
```
스레드는 Runnable인터페이스를 implement한다. 그래서 Thread클래스는 Runnable을 생성자로 받아와야하는데 이때 Runnable의 의미는 말그대로 해당 run() 메소드를 실행을 하는것이 중요하기에 Runnable을 사용하는 것이다.
```
    Callable callable = new Callable<Integer>() {
            @Override
            public Integer call() throws Exception {
                return result;
            }
        };
    ExecutorService executor = Executors.newFixedThreadPool(THREADCOUNT);
    Future<Integer> future = executor.submit(callable);
    Integer result = future.get();
```
ExecutorService.submit() 메소드는 전달받은 Callable 객체를 내부 메커니즘에 따라 지정한 때에 실행한다. 예를 들어, 위 경우 callable객체는 큐에 저장되었다가 가용한 쓰레드가 생길 때 callable.call() 메소드가 실행될 것이다.
Callable.call() 메소드가 ExecutorService.submit() 메소드에 전달될 때 곧 바로 실행되는 것이 아니기 때문에 리턴값을 바로 구할 수 없다. 이 리턴값은 미래의 어느 시점에 구할 수 있는데, 이렇게 미래에 실행되는 Callable의 수행 결과 값을 구할 때 사용되는 것이 Future이다. Future.get() 메소드는 Callable.call() 메소드의 실행이 완료될 때 까지 블록킹되며, Callable.call() 메소드의 실행이 완료되면 그 결과값을 리턴한다.
<br></br>
<br></br>
그리고 이러한 Runnable과 Callable은 Executor 를 이용하여 쓰레드를 관리하는데 많이 이용된다.
!![interface](/plug-android-internship2/document/images/runnable1.png)
```
Executor 인터페이스:
제공된 작업(Runnable 구현체)을 실행하는 객체가 구현해야 할 인터페이스. 이 인터페이스는 작업을 제공하는 코드와 작업을 실행하는 메커니즘의 사이의 커플링을 제거해준다.

ExecutorService 인터페이스:
Executor의 라이프사이클을 관리할 수 있는 기능을 정의하고 있다. Runnable 뿐만 아니라 Callable을 작업으로 사용할 수 있는 메소드가 추가로 제공된다.

ScheduledExecutorService:
지정한 스케쥴에 따라 작업을 수행할 수 있는 기능이 추가되었다.
```
### 3. 다음 프로젝트에서 Runnable을 사용하는 이유.
```
<프로젝트>
사용자가 구현한 onResponse() -> 
HttpRequest의 deliveryResponse()로 onResponse() wrapping ->
Runnable로 deliveryResponse() wrapping -> 
Executor()로 Runnable wrapping 그리고 main looper를 
받아온 handler를 통해 runnable 실행.
mResponsePoster = new Executor() {
            @Override
            public void execute(Runnable command) {
                handler.post(command);
            }
        };

즉, 해당 Executor를 실행시키면 Runnable안의 deliveryResponse() 안의 
사용자가 구현한 onResponse()가 main looper에서 실행 
```
내 프로젝트에서는 오로지 사용자가 정의한 onResponse() 메소드를 Delivery의 목적으로 **해당 스레드의 main looper**에서 실행시키기 위하여 Runnable이 필요로 하다. 즉, 특정한 메소드를 실행시킨다라는 목적이지, 해당 메소드를 실행시키고 무엇인가를 반환받겠다라는 필요가 없기때문에 Callable을 사용하는 것은 구조적으로 옳지가 않다.
## 7. CountDownLatch
### 1. 기능 소개
스레드들 간의 동기화를 해야할 때 사용한다. CountDownLatch 는 생성할 때 1 이상의 카운트를 인자값으로 받는다. 그리고 특정 메소드 내부에서 await() 메소드로 대기 상태를 만들어주고  CountDownLatch 를 생성할 때 설정한 count 가 0이 되기만들 기다렸다가 0이 되는 순간 대기 상태를 해제한다. 원리는 아래 그림과 같다.<br>
![countdown1](/plug-android-internship2/document/images/countdown1.png)<br>
### 2. 예제 코드
```
public class main {
	private final static int THREADS = 10; 
	private static CountDownLatch lacth = new CountDownLatch(THREADS);
	public static class RandomSleepRunnable implements Runnable {
		private static Random random = new Random(System.currentTimeMillis());
		@Override
		public void run() {
			int delay = random.nextInt(1001) + 1000;
			Thread.sleep(delay);
			lacth.countDown();
		}
	}
	public static void main(String[] args) {
		for(int i = 0; i < THREADS; ++i) {
			new Thread(new RandomSleepRunnable(i)).start();
		}
		try {
			lacth.await();
			// 아래와 같이 TimeOut 을 설정할 수 있다.
			// 아래의 경우는, 만약 2000ms 동안 latch 의 카운트가 0 되지 않는다면
			// wait 상태를 해제하고 다음 동작으로 넘어간다.
			//lacth.await(2000, TimeUnit.MILLISECONDS);
		} catch (InterruptedException e) {
			e.printStackTrace();
		}
	}
}
```
## 3. 다양한 종류의 동기화
### 1. 멀티 스레드간에 작업의 실행에 목적을 둔다면 "Executor와 Runnable"을 사용하자.
### 2. 멀티 스레드간에 작업의 완료에 따른 특정한 값의 반환에 목적을 둔다면 "ExecutorService와 Callable"을 사용하자.
### 3. 멀티 스레드간에 작업이 분리되는 경우 "CountDownLatch"를 사용하자.
- 많은 양의 데이터 정렬, 최대, 최소값 찾는 경우.<br>
- 많은 양의 데이터를 합산하는 경우.<br>
- 네트웍을 스캔하는 경우.<br>
- 각각의 스레드에서 리퀘스트를 생성한 후, 해당 리퀘스트들이 동시에 완료가 되었음을 알고 싶을 경우.<br>
### 4. 작업이 분리될 수도 있고 아닐 수도 있는 단계가 있는 작업은 "CyclicBarrier"를 사용하자.
- 예를 들어서 게임의 단계를 배리어도 두고 여러 스레드의 작업을 제어할 수 있다. 1단계를 지나면서, 랭킹정보, 개인정보, 게임정보등등을 가져오는 스레드를 실행하고, 필요한 정보를 다 가져온 뒤에 화면을 넘기는 예로 사용할 수 있다.<br>