# About
전역 변수로 사용하지 않고 **객체를 하나만 생성**하도록 하며, 생성된 객체를 **어디에서든지 참조할 수 있도록** 하는 패턴이다.

# UML Class
<div align="center">
  <img src="https://github.com/Glory-Day/DesignPattern/blob/main/Resources/Singleton%20Pattern/UML_Class_Image_1.png" alt=UML_Class_1></img>
  <p><b>추상 팩토리 패턴 UML 클래스</b></p><br>
</div>

+ `instance` : 생성된 객체 인스턴스.
+ `Singleton()` : 객체를 생성하는 생성자.
+ `getInstance()` : 객체를 반환하는 메소드.

# Example
기본적인 싱글톤이다.
```cpp
class Singleton {
private:
    static Singleton* _instance;

    Singleton() {}
    Singleton(const Singleton& other) {}
    ~Singleton() {}

public:
    static Singleton* getInstance() {
        if (_instance == nullptr) _instance = new Singletone();
        return _instance;
    }
};
```

위 싱글톤 클래스는 다음과 같은 특징을 가진다.
+ 생성자, 소멸자, 복사 생성자를 `private`로 설정해서 객체가 외부에서 생성, 소멸, 복사되는 것을 방지한다.

## Problem
위 싱글톤 클래스는 다음과 같은 문제를 가진다.
+ 정적 객체이기 때문에, 다른 전역 객체의 생성자에서 참조하고 싶은 경우 문제가 발생한다. 이유는 C++ 표준에서는 전역 객체들의 생성 순서가 명확히 정의되지 않기 때문이다.
+ 최초에 두 개의 `Thread`가 연속으로 `getInstance()`를 호출했을때 `_instance`의 `NULL` 체크에서 두 `Thread`가 모두 `NULL`이 될 가능성이 있다.

## Solution
# Code