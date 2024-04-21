# 메서드
- 메서드란, ‘어떤 기능을 수행하기 위한 코드들을 묶어놓은 것’이며, 
여기에서 ‘어떤 기능을 수행한다’는 것은 데이터를 입력받아 입력 받은 데이터에 일련의 처리를 가한 후, 그 결과값을 반환하는 것을 의미한다.

### 함수 : 
- 특정 기능을 수행하는 코드들을 묶은 것. 
클래스 외부에 정의
```
    // 함수
    public static int add(int a, int b) {
        return a + b;
    }
```
### 메서드 : 
- 클래스 내에 포함되어 있는 함수.
클래스나 객체 안에 정의
```
    // 메서드
    public void printMessage() {
        System.out.println("이것은 메서드입니다.");
    }
```
> 메서드와 함수의 각기 다른 호출 방법
```
public class Ex04 { // 편의를 위하여 함수라 적었으나 'Example' 클래스 안에 정의하기에 메서드가 맞음
    // 함수
    public static int add(int a, int b) {
        return a + b;
    }

    // 메서드
    public void printMessage() {
        System.out.println("메서드");
    }

    public static void main(String[] args) {
        // 함수 호출
        int result = add(5, 3);
        System.out.println("5 더하기 3 = " + result);

        // 메서드 호출
      Ex04 example = new Ex04(); // 클래스 참조하여 인스턴스 생성
      example.printMessage(); // dot notation(점 표기법)을 사용하여 메서드 호출
    }
}
```
> 다만 우리가 배우고 있는 JAVA의 모든 코드는 클래스 내부에 존재하며, 이러한 코드 블록은 메서드로 정의함, 고로 구분하지 않고 모두 메서드라고 부름

>> ps. 함수는 보통 절차 지향 프로그래밍 언어에서 사용됌



### 반환형과 리턴값 
- 형식이 다르면 오류가 날 수 있음

```
public class Ex06 {
    // 잘못된 예시: 반환형과 리턴값의 형식이 다름
    public static int add(int a, int b) {
        //return "결과: " + (a + b); // 정수 타입이 아닌 문자열을 반환하려 함
        return (a+b);
    }

    public static void main(String[] args) {
        int result = add(3, 5);
        System.out.println(result);
    }
}
```


### 메서드는 경우에 따라서 매개변수가 필요 없을 수 있음
- 외부 정보나 입력값 없이 내부에서 정의된 작업을 수행할때.

현재 날짜 출력 
```
import java.util.Date;

public class Ex07 {// 매개변수가 없는 메서드
    public void printDateTime() {
        Date now = new Date(); // 현재 날짜와 시간을 얻어오는 객체 생성
        System.out.println("현재 날짜와 시간: " + now);
    }

    public static void main(String[] args) {
        Ex07 example = new Ex07(); // Ex07 클래스의 객체 생성

        // 매개변수가 없는 메서드 호출
        example.printDateTime();
    }
}
```

> 특정 횟수만큼 반복되는 메서드 (반복문)
```
public void sayMyName() {
        for (int i = 0; i < 5; i++) {
            System.out.println("허경영");
        }
    }

    public static void main(String[] args) {
        Ex08 example = new Ex08(); // Example 클래스의 객체 생성

        // 매개변수가 없는 메서드 호출
        example.sayMyName();
    }
```


### return과 void의 차이점

#### return
- void를 사용하지 않을땐, 반드시 return 값을 반환해야한다
- reuturn이 실행되면 메서드는 즉시 종료
- 실행한 메서드를 종료하고, 호출 한 곳으로 반환된다.

```
public class Ex11 {
    public static int add(int a, int b) {
        return a + b; // 두 정수를 더한 결과 반환
    }

    public static void main(String[] args) {
        int result = add(3, 5); // add 메서드 호출하고 반환된 값을 result 변수에 저장
        System.out.println("결과: " + result); // 변수에 저장된 값을 출력
    }
}
```
#### void
- return 필수 X
- Java에서 메서드는 리턴값이 어떤 형태인지 표시해야한다.
- 리턴값이 없을 때 void를 사용하는 것

```
public class Ex12 {

    public void printMessage(){
        System.out.println("안녕하세요");
    }

    public static void main(String[] args) {
        Ex12 print = new Ex12();
        print.printMessage();
    }
}
```