## String, StringBuffer, StringBuilder의 차이점 및 장단점

먼저 String과 다른 클래스(StringBuffer, StringBuilder)의 차이점을 알아보겠습니다.  

두 문자열 클래스의 아주 기본적인 차이는 String은 immutable(불변함)하고, StringBuffer는 mutable(변함, 변하기 쉬운)하다는 것입니다.  

String 객체는 한 번 생성되면 할당도니 메모리 공간이 변하지 않습니다. + 연산자 또는 concat 메서드를 통해 기존에 생성된 String 클래스 객체 문자열에 다른 문자열을 붙여도 기존 문자열에 새로운 문자열이 붙는 것이 아니라, 새로운 String 객체를 만든 후, 새 String 객체에 연결된 문자열을 저장하고, 그 객체를 참조하도록 합니다.  
(즉, String 클래스 객체는 Heap 메모리 영역(가비지 컬렉션이 동작하는 영역)에 생성되며, 한 번 생성된 객체의 내부 내용을 변화시킬 수 없습니다. 기존 객체가 제거되면 Java의 가비지 컬렉션이 회수합니다)  

**StringBuffer와 StringBuilder 클래스의 차이점**

String Buffer는 각 메서드 별로 Synchronized Keyword가 존재하며, 멀티스레드 환경에서도 동기화를 지원합니다. 하지만, String Builder는 동기화를 보장하지 않습니다.  
그렇기 때문에 멀티스레드 환경이라면 값 동기화 보장을 위해 StringBuffer를 사용하고, 단일 스레드 환경이라면 StringBuilder를 사용하는 것이 좋습니다. 단일 스레드 환경에서 StringBuffer를 사용한다고 문제가 되는 것은 아니지만, 동기화 관련 처리로 인해 StringBuilder에 비해 성능이 좋지 않습니다.  

JDK 1.5 이전 버전에서는 문자열 연산 시 조합된 문자열을 새로운 메모리에 할당하여 참조하여 성능상의 이슈가 있었다(String 클래스 동작 방식)  
그러나 1.5 이후 버전에서는 컴파일 단계에서 String 객체를 사용하더라도 StringBuilder로 컴파일 되도록 변경 됨(String클래스를 활용해도 StringBuilder와 성능상의 차이 없음)

단순히 성능만 놓고 본다면 연산이 많은 경우  
**StringBuilder > StringBuffer >>> String**