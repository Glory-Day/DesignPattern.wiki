# About
**객체의 결합**을 통해 **기능을 동적으로 유연하게 확장할 수 있게 해주는 패턴이다.** 기본 기능에 추가할 수 있는 기능의 종류가 많은 경우에 각 추가 기능을 `Decorator` 클래스로 정의한 후 필요한 `Decorator` 객체를 조합함으로써 **추가 기능의 조합을 설계하는 방식이다.**

# UML Class

<div align="center">
  <img src="https://github.com/Glory-Day/DesignPattern/blob/main/Resources/Decorator%20Pattern/UML_Class_Image_1.png" alt=UML_Class_1></img>
  <p><b>데코레이터 패턴 UML 클래스</b></p><br>
</div>

+ `Component` : 기본 기능을 뜻하는 `ConcreteComponent`와 추가 기능을 뜻하는 `Decorator`의 공통 기능을 정의. 즉, 클라이언트는 `Component`를 통해 실제 객체를 사용한다.
+ `ConcreteComponent` : 기본 기능을 구현하는 클래스.
+ `Decorator` : 많은 수가 존재하는 구체적인 `Decorator`의 공통 기능을 제공.
+ `ConcreteDecoratorA`, `ConcreteDecoratorB`
  - `Decorator`의 하위 클래스로 기본 기능에 추가되는 개별적인 기능을 뜻한다.
  - `ConcreteDecorator` 클래스는 `ConcreteComponent` 객체에 대한 참조가 필요한데, 이는 `Decorator` 클래스에서 `Component` 클래스로의 **합성(Composition)** 관계를 통해 표현된다.

# Reference
## 합성 관계
생성자에서 필드에 대한 객체를 생성하는 경우이다. 전체 객체의 라이프 타임과 부분 객체의 라이프 타임은 의존적이다. 즉, 전체 객체가 없어지면 부분 객체도 없어진다.

# Example
## problem

<div align="center">
  <img src="https://github.com/Glory-Day/DesignPattern/blob/main/Resources/Decorator%20Pattern/UML_Class_Image_2.png" alt=UML_Class_2></img>
  <p><b>커피 음료 UML 클래스</b></p><br>
</div>

커피 클래스들은 `Beverage` 클래스를 상속 받아서 `cost()`를 각각 가격에 맞추어 구현하는 구조이다.

<div align="center">
  <img src="https://github.com/Glory-Day/DesignPattern/blob/main/Resources/Decorator%20Pattern/UML_Class_Image_3.png" alt=UML_Class_3></img>
  <p><b>새롭게 커피 음료들을 추가하는 경우의 UML 클래스</b></p><br>
</div>

커피의 종류가 별로 없는 경우에는 상관없지만, 커피의 종류가 계속 추가되는 경우에는 위 UML처럼 새로운 커피 클래스를 계속 작성해서 추가해줘야한다.

<div align="center">
  <img src="https://github.com/Glory-Day/DesignPattern/blob/main/Resources/Decorator%20Pattern/UML_Class_Image_4.png" alt=UML_Class_4></img>
  <p><b>재료들을 추가하는 경우의 UML 클래스</b></p><br>
</div>

## Solution