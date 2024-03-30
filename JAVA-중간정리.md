# 싱글톤 클래스만들기

> **①생성자를 private**

> **②자신참조하는 private static 변수 만들기**

>  **③public static 자신타입 getInstance(){**


	if( t == null){
		t = new 생성자();
	}
	reutrn t;`** 

* ` public > protected > () > private`
* `final : 상속 x 오버라이딩 x`
* `static:`    
* `abstract : 객체 생성 x, 상속 가능`
*  `추상클래스는 상속 ok  new X`
 


###   <1~5>  **자료형**

>  기본(8) 

          정수(byte, short, int, long),
          실수(float, double), 불린(true/false), 캐릭터

>  참조 

           4byte, String, Scanner, Car, Time ..

>  연산자 

           > < >= <= || &

>  제어문

	조건문 : if / switch - (정수,캐릭터 타입 등)
	반복문 : for, while, do~while, for( : )

### <6~OOP> 
       Object Oriented Programming
* Class : 
* 멤버변수 : 속성
* 멤버메소드 : 기능
* 상속
        
        class Child extends Parenats {
        }

