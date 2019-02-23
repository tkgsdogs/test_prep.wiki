~~~
//확인하기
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













package lecture20190223;

import java.util.Scanner;

public class lol_Q3 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		@SuppressWarnings("resource")
		Scanner scan = new Scanner(System.in);
		int i, j;
		String aa;
		String bb;
		String cc = null;
		String dd = null;
		String ee = null;
		String ff = null;
		String gg = null;
		String member1 = null;
		String member2 = null;
		String member3 = null;
		String member4 = null;
		int a = (int) (Math.random() * 3);
		int b = (int) (Math.random() * 2);
		int c = (int) (Math.random() * 1);
		if (a == 0) {
			aa = "원딜";

		} else if (a == 1) {
			aa = "탑";
		} else if (a == 2) {
			aa = "미드";
		} else if (a == 3) {
			aa = "서포트";
		} else {
			aa = "정글";
		}
		int b = (int) (Math.random() * 2);
		if (b == 1) {
			bb = "레드팀";
		} else {
			bb = "블루팀";
		}

		System.out.println("파티원의 수를 정해주세요 :");
		int n = scan.nextInt();
		while (n <= 5) {
			System.out.println("게임을 선택 하시오  1. 일반게임  2. 랭크게임  3. 우르프  4. 단일챔피언  5. AI");
			int scan_1 = scan.nextInt();
			if (scan_1 == 1) {
				cc = "일반게임";
			} else if (scan_1 == 2) {
				cc = "랭크게임";
			} else if (scan_1 == 3) {
				cc = "우르프";
			} else if (scan_1 == 4) {
				cc = "단일챔피언";
			} else if (scan_1 == 5) {
				cc = "AI";
			}
			for (i = 0; i < 5; i++) {

			}
			if (n == 5) {
				dd = "파티원1";
				ee = "파티원2";
				ff = "파티원3";
				gg = "파티원4";
			} else if (n == 4) {
				dd = "파티원1";
				ee = "파티원2";
				ff = "파티원3";
				gg = "외부원1";
			} else if (n == 3) {
				dd = "파티원1";
				ee = "파티원2";
				ff = "외부원1";
				gg = "외부원 2";
			} else if (n == 2) {
				dd = "파티원1";
				ee = "외부원1";
				ff = "외부원2";
				gg = "외부원3";
			} else if (n == 1) {
				dd = "외부원1";
				ee = "외부원2";
				ff = "외부원3";
				gg = "외부원4";
			}
			System.out.println(cc + "을 선택했습니다. 일반게임을 매칭을 하겠습니다............");
			System.out.println("");
			System.out.println("게임이 매칭되었습니다.");
			System.out.println("팀진영은 " + bb + " 입니다.");
			System.out.println("페이커님의 포지션은" + aa);
			System.out.println(dd + "의 포지션은" + member1);
			System.out.println(ee + "의 포지션은" + member2);
			System.out.println(ff + "의 포지션은" + member3);
			System.out.println(gg + "의 포지션은" + member4);
		}

	}

}
~~~