~~~
프로그래밍이란 컴퓨터에게 어떤 일을 할 수 있도록 명령을 내리는것.

컴파일링이란 프로그래밍을 기계어로 바꾸는것.

개체지향이란 각 개체를 가지고 조합하는 방식.

컴퓨터의 3대 구성요소는 cpu, memory, i/o devices이다.

클래스는 자바 프로그램의 구성요소이다.

main 메소드는 프로그램의 수행의 시작점이 되는 지점이다.

println()메소드는 괄호안의 변수를 출력하고 한줄을 띄우는것.

변수란 값을 저장하기 위한 공간이다.

타입이란변수의 형태이다. 예 : int long double string ...

연산자는 특정 연산을 수행하는 기호를 뜻한다.



//확인하기

대입연산자란 "=" 연산자

연산자 우선순위란 연산자를 순위별로 나뉘어 무엇을 먼저 연산하는지 하는것?

문자열을 연결하는 방법은"text" + "text"

정수간의 나눗셈 연산시 주의 할 점은 연산자 우선순위이다.

type mismatch는 대입하려는 값과 대입대항인 변수의 형태가 일치해야한다.

int a = 2;
double b = 2;
int d = (int)10.4;
double e = 2/3

캐스팅은 개발자가 소스코드에 명시하여 변환하는 것을 뜻한다.

String 을 int 로 바꾸려면 :

	String five = "" + 5;


int 를 String 으로 바꾸려면 :

	int count = integer.parselnt("50")

//연습문제
package test;

public class test_chamber {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		String name = "박재윤";
		int age = 23;
		double weight = 74.5;
		boolean likecoffee = true;

		System.out.println("이름 : " + name);
		System.out.println("나이 : " + age);
		System.out.println("체중 : " + weight);
		System.out.println("커피를 좋앟나요?" + likecoffee);
	}

}




//연습문제

package test;

public class test_chamber {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		double euro = 1281.62664;
		double dollar = 1091.70306;
		double won = 58 * euro + 32 * dollar;
		System.out.println(won);
	}

}


package test;

public class test_chamber {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int degree = 77;
		double celcius = (degree - 32) / 1.8;
		System.out.println(celcius);
	}

}


package test;

public class test_chamber {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int basePay = 8000;
		int worktime = 160;
		int pay = basePay * worktime;
		System.out.println(pay);
	}

}
~~~