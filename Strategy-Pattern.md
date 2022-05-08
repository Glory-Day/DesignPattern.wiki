# About
> 객체들이 할 수 있는 행위(Method) 각각에 대해 전략 클래스를 생성하고, 유사한 행위들을 캡슐화하는 인터페이스를 정의하여, 객체의 행위를 동적으로 바꾸고 싶은 경우 직접 행위를 수정하지 않고 전략을 바꿔주기만 함으로써 행위를 유연하게 확장하는 방법이다.

# UML Class
<div align="center">
  <img src="https://github.com/Glory-Day/DesignPattern/blob/main/Resources/Strategy%20Pattern/UML_Class_Image_1.png" alt=UML_Class_1></img>
  <p>전략 패턴 UML 클래스</p><br>
</div>

+ `Strategy` : 인터페이스나 추상 클래스로 외부에서 동일한 방식으로 메소드를 호출하는 방법을 명시
+ `ConcreateStrategyA, B` : `Strategy`에서 명시한 메소드를 실제로 구현한 클래스
+ `Context` : `Strategy`를 이용하는 역할. 필요에 따라 동적으로 구체적인 전략을 바꿀 수 있도록 `setter` 속성을 포함

# Example