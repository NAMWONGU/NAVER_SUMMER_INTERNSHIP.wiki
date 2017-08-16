otto github 주소 : [opensource site](https://github.com/square/otto/)
### otto 동작 방식

```
1. <Subscribing> - 이벤트가 발생했을때 수행할 메소드를 삽입. 무조건 하나의 Event 객체를 파라미터로 전달.
해당 이벤트에서 원하는 변수,리스트 등을 받아서 작업을 처리.
	@Subscribe
	public void onChanged(Event event) {}

2. 현재 클래스에 존재하는 Subscribe와 Produce annotation을 찾아서 Bus객체에 이벤트 리스너 등록
	Bus.register(this);

3. <Publishing> - Bus객체에서 해당 Event 객체를 Subscribing하는 이벤트를 발생시킨다.
	Bus.post(new Event());

4. 이벤트 리스너 등록해제
	Bus.unregister(this);

```
### otto 주요 클래스

1. Subscribe, Produce annotation

```
특정 클래스에서 otto를 통한 이벤트 전달을 위한 method 구분을 위해서 Subscribe와 Produce annotation을 정의.
해당 annotation은 아무런 data 없이 오로지 otto에 사용된다는 구분만을 전달하기 위해서 사용됨. 
Bus객체에서 Register시, handlerFinder에 의해 찾아진다. 
```

2. Bus
-변수
```
handlersByType, producersByType : Bus.reguster(object)에서 object에 존재하는 1번에 등록된 annotaion을 가진 모든 메소드를 찾아서
해당 메소드의 Event객체의 type에 따라 메소드가 EventHandler, EventProducer에 등록이 됨. 
예를 들어 어떤 클래스 A에  @Subscribe
	public void onChanged(Event event) {} 라는 메소드를 등록할 경우, 해당 Event type에 따라 해당 메소드가 등록이 됨.

identifier : bus 구별을 위한 식별자. Default는 main으로 Main Thread의 실행흐름에서 이벤트를 실행되도록 함.

enforcer : register, unregister, post 에서 동작하는데 해당 함수가 실행되는 곳이 identifier에서 결정된 스레드 흐름이 아닐 경우 강제로 Error를 발생시킴. (identifier가 Default로 동작될 경우, 해당 함수가 실행되는 곳이 Main Thread가 아닐 경우 동작이 멈추게 됨.)

handlerFinder : 특정 클래스에 존재하는 Subscribe와 Produce 를 찾아냄.

eventsToDispatch : 보낼 이벤트들의 큐를 ThreadLocal을 통해 관리한다. 
만약 여러 스레드에서 이벤트를 발생시킬 경우, 큐의 수명을 해당 스레드가 존재할때만 유지하게 하도록 스레드 로컬을 사용한다. 
(Default모드일 경우에는 의미 없음)
```
-메소드
```
register(Object object): object에 있는 모든 Subscriber와 Producer 메소드를 handlersByType, producersByType에 등록.
이미 subscriber가 있는데 producer를 등록하면, 각 subscriber는 producer를 호출한 결과의 값으로 호출된다.(반대의 경우도)

unregister(Object obejct): object에 있는 모든 handler와 producer 메소드 등록해제

post(Object event): 모든 등록된 handler에게 event를 post
event를 subscribe하고 있는 handler가 없으면 DeadEvent로 repost
```
3. EventHandler (@Subscribe) <br></br>
taget, method를 받아서 method.invoke(target, event)로 이벤트를 다룬다.

4. EventProducer (@Produce) <br></br>
target, method를 받아서 method.invoke(target)으로 이벤트를 만들어서 리턴한다.

5. AnnotatedHandlerFinder <br></br>
@Subscribe, @Produce로 annotation된 메소드를 찾는다.
