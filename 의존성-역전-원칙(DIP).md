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

<b>오늘날 DIP를 구현하는 가장 인기있는 방법은 `종속성 주입(Dependency Injection)` 태크닉을 활용하는 것이다. 종속성 주입은 `Boost.DI`와 같은 라이브러리를 이용해 어떤 컴포넌트의 종속성 요건이 자동적으로 만족되게 한다는 의미이기도 하다.</b>

예를 들기 위해 자동차를 생각하면, 이 자동차는 앤진과 로그 기능을 필요로 한다고 한다. 즉, 이 두 기능에 자동차가 의존성을 가진다. 먼저, 엔진을 다음과 같이 정의할 수 있다.
```cpp
struct Engine {
    float volumn = 5;
    int horse_power = 400;

    friend ostream& operator <<(ostream& os, const Engine& obj) {
        return os << "volumn: " << obj.volumn << " horse_power: " << obj.horse_power;
    }
};
```
<br>이제 자동차에 엔진을 제공할 때 `IEngine` 인터페이스를 따로 추출할지 말지는 설계 차원의 의사 결정이다. 만약 엔진들이 어떤 계층을 이루거나, 테스트를 위한 `NullEngine`이 필요하다면 엔진을 추상화하여 `IEngine` 인터페이스를 따로 추출해야 한다.

로깅의 경우도 여러 가지 방법으로 할 수 있으므로 `ILogger` 인터페이스를 두는 것이 좋을 것이다.
```cpp
struct ILogger {
    virtual ~ILogger() {}
    virtual void Log(const string& s) = 0;
};
```
<br>이 인터페이스의 구현 클래스로 아래와 같이 `ConsoleLogger`가 있을 수 있다.
```cpp
struct ConsoleLogger : ILogger {
    ConsoleLogger() {}

    void Log(const string& s) override {
        cout << "LOG: " << s.c_str() << endl;
    }
};
```
<br>우리가 정의할 자동차는 엔진과 로깅 두 컴포넌트 모두에 의존하므로 두 컴포넌트를 내부에서 접근할 수 있어야 한다. 이를 위해 포인터를 사용할 수도 있고, 참조를 사용할 수도 있다. 이 부분은 전적으로 개발자의 자유이다. 여기서는 생성자 인자로 받아 `unique_ptr`/`shared_ptr`로 저장하기로 한다.
```cpp
struct Car {
    unique_ptr<Engine> engine;
    shared_ptr<ILogger> logger;

    Car(unique_ptr<Engine> engine, const shared_ptr<ILogger>& logger) : engine{move(engine)}, logger{logger} {
        logger->log("making a car");
    }

    friend ostream& operator <<(ostream& os, const Car& obj) {
        return os << "car with engine: " << *obj.engine;
    }
};
```
<br>`Car`의 생성자에 `make_unique`/`make_shared`의 호출이 있으리라 생각했을 수도 있지만, `종속성 주입`에서는 그렇게 하지 않는다. 대신 `Boost.DI`를 이용한다.

먼저, `ILogger`를 `ConsoleLogger`에 연결하는 `bind`를 정의한다. 이 정의는 "누구든 `ILogger`를 요청하면 `ConsoleLogger`를 전달해야한다."라는 것을 의미한다.
```cpp
auto injector = di::make_injector(di::bind<ILogger>().to<ConsoleLogger>());
```
<br>위 코드로 `injector`가 설정되었으므로 아래와 같이 `Car`를 생성하여 이용할 수 있다.
```cpp
auto car = injector.create<shared_ptr<Car>>();
```
<br>위 코드는 온전히 인스턴스화된 `Car` 객체를 가르키는 `shared_ptr<Car>`를 만든다.

이러한 접근 방법의 <b>가장 큰 장점은 사용할 `ILogger` 인스턴스의 타입을 바꿀 때 단 한 곳, 즉, `bind`가 수행되는 부분만 수정하면 자동으로 `ILogger`를 사용하는 모든 곳에 적용된다는 점이다. 이러한 방식은 단위 테스트도 쉽게 할 수 있게 해준다.</b>

<b>단 한 줄만 수정하여 종속성이 있는 객체에 실제 동작하는 구현 객체를 사용할 수도 있고 테스트용 더미 객체를 사용하게 바꿀 수도 있다.</b> 