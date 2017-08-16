1,2,3,4,5,6,7,8,9,10,(11~14생략),15,(17,19 생략)<br>
16,17,18,19,20,21,22
## 객체 생성과 소멸
### (항목1) 생성자 대신 static factory method 사용.
1. 생성자 대신 자기이름을 가질 수 있다.
```
<example>
public static Boolean valueOf(boolean b) {
    return b ? Boolean.TRUE : Boolean.FALSE;
}
```
2. 생성자와 달리 호출될 때마다 매번 새로운 객체를 생성할 필요가 없다.
```
<instance 제어 클래스>
- 싱글톤 (항목3)
- 인스턴스 생성불가(생성자를 private 으로) (항목4)
- 불변클래스 클래스를 final로 지정하여 상속을 막고, 모든 필드를 final로 지정. (항목15)
    1. 상속을 막는 방법에는 클래스를 public으로 하여도 모든 멤버를 private으로 하여 막을 수 있다.
    2. 가변이 되는 상황이 없다면 크기가 작은 클래스는 불변으로 만든다.
    3. 크기가 큰 클래스의 경우, 성능의 문제로 인해서 어쩔수 없이 가변으로 만들어야 할 경우, 가능한 가변을 적게 사용한다.
```
3. 자신의 클래스 instance만 반환하는 생성자와는 달리 어떤 subtype 객체도 반환할 수 있다.
### (항목2) 매개변수가 많을 경우 빌더 고려.
```
public class CustomButtonDialog extends Dialog {
    private Builder mBuilder;
    private CustomButtonDialog(Builder builder) {
        super(builder.mContext, android.R.style.Theme_Dialog);
        mBuilder = builder;
    }

    public static class Builder {
        private final Context mContext;
        private final String mTitle;
        private final String mMessage;
        //필수적으로 사용해야 하는 것들은 생성자로 받음.
        private String mPositiveBtnMessage;
        private String mNegativeBtnMessage;
        private View.OnClickListener mPositiveClickListener;
        private View.OnClickListener mNegativeClickListener;
        //선택적으로 값을 받아와야 할 경우는 다음과 같이 선택적으로 받음.
        public Builder(Context context, String title, String message) {
            this.mContext = context;
            this.mTitle = title;
            this.mMessage = message;
        }

        public Builder setPositiveButton(String positiveBtnMessage, View.OnClickListener positiveClickListener) {
            this.mPositiveBtnMessage = positiveBtnMessage;
            this.mPositiveClickListener = positiveClickListener;

            return this;
        }

        public Builder setNegativeButton(String negativeBtnMessage, View.OnClickListener negativeClickListener) {
            this.mNegativeBtnMessage = negativeBtnMessage;
            this.mNegativeClickListener = negativeClickListener;

            return this;
        }

        public CustomButtonDialog build() {
            return new CustomButtonDialog(this);
        }

        public void show() {
            build().show();
        }
    }
}
```
### (항목5) 불필요한 객체생성은 피하자.
1. 쓸데없이 객체 생성하지말고 재사용 할 것. 특히 불변객체는 무조건.
2. 반복적으로 객체가 생성되는 것은 static으로 비효율적인 객체생성을 막기.
```
특히 Date객체나 그런것들을 만들기 위해 사용하는 재사용을 막고 한번만 호출할 것.
```
3. 의도하지 않은 오토박싱을 주의할 것.
> **autoboxing** <br></br> primitive data를 이에 대응되는 boxed primitive 클래스 객체를 활용한다.
4. 생성자가 하는일이 거의 없는 작은 객체의 생성과 재사용은 비용이 적게 들어 활용해도 무방하나, 비용이 큰 경우에는 객체 풀을 만들어 사용하는 것도 좋다.
### (항목6) 쓸모 없는 객체 참조 제거하자.
1. Stack을 구현할 때, return element[--size]를 통해 pop을 할 경우, 실제 size가 작아졌기에 더이상 element[size]를 사용하지 않는 경우가 있을 수 있다. 이런 경우에는 항상 element[size] = null로 만들어 해당 객체가 참조하는 것을 제거시켜줘야 한다. 그래야 garvage collector가 수거를 해갈 수 있다.
### (항목7) finalizer 사용은 피하기.
> **파이널라이저** <br></br> 클래스에 정의하는 finalize() 메소드를 말하는데 가비지 컬렉터가 객체를 없애기 전에 finalize()메소드를 호출해준다. 그러나 반드시 실행된다는 보장도 없고, 해당 파이널라이즈 스레드가 다른 스레드보다 우선순위가 낮게 설정 되어있을 경우 오히려 그 스레드 순위에 묵여서 해당 객체들이 사라지지 않고 계속 유지가 될 수도 있다.
## Object class의 공통 method 처리하기.
### (항목8) equals 메소드 오버라이딩의 경우, 보편 제약 따르기.
다음과 같은경우, 오버라이딩 하지 않고 그대로 사용한다.
#### 1. 클래스가 각 인스턴스 본래부터 유일한 경우(identical 한지 아닌지를 따지는 경우)
즉 어떤 객체를 참조하느냐가 더 중요한 경우가 있다. (Trhead 클래스와 같이) 
<br></br>이런 경우는 == 연산자를 사용하는 Object 의 equals를 그대로 사용한다.
#### 2. 두 인스턴스가 논리적으로 같은지 검사하지 않아도 될경우
#### 3. 이미 super class에서 equals메소드를 오버라이딩 한 경우
#### 4. 절대로 equals 메소드가 호출되지 말아야 할 경우
```
@Override
public boolena equals(Object o) {
    throw new AssertionError();//method가 절대로 호출되면 안됨.
}
```
이런식으로 처리 할 수 있다.
그 외에 논리적으로 Overriding 해야하는 경우, 
1. 재귀적이다. ==> x.equals(x)는 반드시 true
2. 대칭적이다. ==> x.equals(y) = y.equals(x) = true
3. 이행적이다. ==> x.equals(y) = y.equals(z) = x.equals(z) = true
4. 일관적이다. ==> x.equals(y)를 여러번 호출하더라도 같은 값이 반환되어야 함.
5. null이 아닌 모든 참조 값 x에 대해, x.equals(null)은 항상 false를 반환되어야 한다.
### (항목9) equals 메소드 override 할 경우 , hashCode 메소드도 같이 override한다.
다음을 지켜주어야 한다.
1. hashCode method는 일관적이어야 한다.
2. 두 객체가 동일하다면, 두 객체는 각각 같은 hashCode가 나와야 한다.
3. 두 객체가 다르다고 해서 항상 다른 hashCode가 나올 필요는 없다. (다만 그렇게 될 경우, hash자료구조들 성능이 향상된다.)
### (항목10) toString 메소드는 항상 오버라이드 하자.
## 클래스와 인터페이스
### (항목16) 상속 대신 composition을 사용할 것.
#### 1. 상속의 안전한 경우와 위험한 경우
**안전함**
- 동일한 프로그래머가 서브 클래스와 슈퍼 클래스의 구현을 관장하는, 같은 패키지 내에서 상속을 하는 것은 안전. 
- 클래스가 상속을 위해 특별히 설계되었으며, 문서화가 잘 된 클래스를 "확장(extends)"의 목적으로 상속하는 것도 안전.<br>

**위험함**
- 서로 다른 패키지에 있으며, 확장을 목적으로 설계되지 않은 일반적인 클래스를 상속받는 것은 위험합니다.
#### 2. 위험함의 이유
- 상속은 캡슐화 ( encapsulation ) 을 위배.
- 차후 슈퍼클래스에 새로운 메소드를 사용하게 될 경우, 서브클래스가 허약하게 됨.
- 클래스 내부 구현을 쓸데없이 노출시킬수도 있음. 더 심각한 경우, 클라이언트가 수퍼클래스를 직접 수정하여 서브클래스의 불변성을 저해할 수 있다.
#### 3. 방법
클래스를 상속하는 대신 기존 클래스(super class로 하려 했던)의 인스턴스를 참조하는 private 필드를 서브 클래스로 만들고자 했던 클래스에 만듭니다. 이런 패턴을 컴포지션(composition) 이라고 합니다. 그리고 새 클래스의 각 인스턴스 메소드에서는 기존 클래스에 포함된 함수들을 호출하여 결과를 반환해줍니다. 이것을 포워딩(forwarding) 이라고 합니다. 