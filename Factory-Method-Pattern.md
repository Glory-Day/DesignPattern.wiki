# About
**객체를 생성 처리를 서브 클래스로 분리해 처리하도록 캡슐화하는 패턴이다.**<br>
즉, 객체의 생성 코드를 별도의 클래스/메소드로 분리함으로써 객체 생성의 변화에 대비하는데 유용하다.

# UML Class

<div align="center">
  <img src="https://github.com/Glory-Day/DesignPattern/blob/main/Resources/Factory%20Method%20Pattern/UML_Class_Image_1.png" alt=UML_Class_1></img>
  <p><b>팩토리 메소드 패턴 UML 클래스</b></p><br>
</div>

+ `Creator` : `factoryMethod()`를 갖는 클래스.
+ `Product` : `factoryMethod()`로 생성될 객체의 공통 인터페이스.
+ `ConcreteCreator` : `factoryMethod()`를 구현하는 클래스로 `ConcreteProduct` 객체를 생성.
+ `ConcreteProduct` : 구체적으로 객체가 생성되는 클래스.

# Example
## Problem
## Solution
# Code
+ [C++ Code](https://github.com/Glory-Day/DesignPattern/tree/main/Patterns/Factory%20Method%20Pattern/Cpp)
+ [C# Code](https://github.com/Glory-Day/DesignPattern/tree/main/Patterns/Factory%20Method%20Pattern/CSharp)