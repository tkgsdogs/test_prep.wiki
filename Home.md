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