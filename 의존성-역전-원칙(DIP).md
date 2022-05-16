# About
<b>의존성 역전 원칙(Dependency Inversion Principal(DIP))</b>란, 다음과 같이 정의된다.<br>
1. <b>상위 모듈이 하위 모듈에 종속성을 가져서는 안된다. 양쪽 모두 추상화에 의존해야 한다.</b>
2. <b>추상화가 세부 사항에 의존해서는 안된다. 세부 사항이 추상화에 의존해야 한다.</b>

위 정의의 의미는 **종속성이 실제 구현 타입이 아니라 인터페이스 또는 부모 클래스에 있어야 한다는 걸 의미한다.**

**이 원칙이 지켜지면 구성에 대한 설정이 편리해지고(configurability) 모듈을 테스트하는 것도 쉬워진다(testability).** 만약 사용하고 있는 프레임워크가 이러한 편이성을 제공한다면 DIP가 잘 적용되었다는 의미이다.

# Example
DIP가 지켜지도록 구현하려면 많은 작업이 필요하다. 위 두 가지 요구사항이 기술하고 있는 것들을 명시적으로 코드를 나타내야 한다.

예를 들어 리포팅은 `ILogger`에 의존해야 하고 이 부분은 아래와 같이 코드로 나타낼 수 있다.
```cpp
class Reporting {
    ILogger& logger;

public:
    Reporting(const ILogger& logger) : logger{logger} {}

    void prepare_report() {
        logger.log_info("Preparing the report");
        ...
    }
};
```
<br>그런데 이 클래스를 인스턴스화하려면 구현 클래스를 호출해야 하는 문제가 있다.

만약 리포팅 클래스가 5개의 서로 다른 인터레이스를 사용해야 하고 또는 `ConsoleLogger`가 자체적으로 다른 종속성을 가지고 있다고 가정하면 아주 많은 코드를 작성해야한다.

오늘날 DIP를 구현하는 가장 인기있는 방법은 종속성 주입(Dependency Injection) 태크닉을 활용하는 것이다. 종속성 주입은 `Boost.DI`와 같은 라이브러리를 이용해 어떤 컴포넌트의 종속성 요건이 자동적으로 만족되게 한다는 의미이기도 하다.