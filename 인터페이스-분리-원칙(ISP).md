# About
<b>인터페이스 분리 원칙(Interface Segregation Principal(ISP))</b>란, <b>"인터페이스는 자신의 쓰임새와 사용에 맞게끔 분리해야 한다."는 원칙이다.</b>

인터페이스가 너무 범용적으로 정의되어 있으면, <b>그 인터페이스의 구현체에 필요없는 추상이 있더라도 구현해야 하는 문제가 생긴다. 또한, 그 인터페이스가 변경될 때마다 사용 여부에 상관없이 구현체를 변경해야 하는 상황까지 생긴다. 이는 개방-폐쇄 원칙(Open-Closed Principle)을 위반한다.</b>

# Example
복합 기능 프린터를 만들기로 가정한다. 이 프린터는 프린트, 스캔, 팩스 기능이 합쳐져 있다. 따라서 다음과 같이 프린터를 정의한다.
```cpp
struct MyFavouritePrinter /*  : IMachine */ {
    void print(vector<Document*> docs) override;
    void fax(vector<Document*> docs) override;
    void scan(vector<Document*> docs) override;
};
```
<br>이제 프린터의 구현을 하청 업체에 맡기려 한다. 하청 업체는 여러 곳이 될 수 있고, 각기 제품 라인업에 따라 기능 조합을 달리 할 수 있다고 가정한다.<br>
<br>각 업체가 복합 기능 프린터를 구현할 수 있도록 아래와 같이 인터페이스를 추출한다.
```cpp
struct IMachine {
    virtual void print(vector<Document*> docs) = 0;
    virtual void fax(vector<Document*> docs) = 0;
    virtual void scan(vector<Document*> docs) = 0;
};
```
<br>여기서 문제가 발생한다. 어떤 업체는 스캔 기능이나 팩스 기능이 필요하지 않을 수 있다. <b>단지 프린트만 만들고 싶을 수 있다. 하지만 이 인터페이스는 모든 기능을 구현하도록 강제한다.</b><br>
<br>ISP가 의미하는 바는 필요에 따라 구현할 대상을 선별할 수 있도록 인터페이스를 별개로 두어야 한다는 것이다. 프린트와 스캔은 서로 다른 동작이므로 인터페이스를 구분하여 나눈다.
```cpp
struct IPrinter {
    virtual void print(vector<Document*> docs) = 0;
};

struct IScanner {
    virtual void scan(vector<Document*> docs) = 0;
};
```
<br>이제 프린터와 스캐너를 기능적인 필요에 따라서 따로따로 구현할 수 있다.
```cpp
struct Printer : IPrinter {
    void print(vector<Document*> docs) override;
};

struct Scanner : IScanner {
    void scan(vector<Document*> docs) override;
};
```
<br>복합기 전체를 나타내는 `IMachine` 인터페이스는 아래와 같이 앞에 인터페이스들을 조합하여 만들 수 있다.
```cpp
struct IMachine : IPrinter, IScanner /* IFax and so on */ {};
```
<br>이 인터페이스로 복합기를 구현한다. `IPrinter`와 `IScanner`의 구현을 재활용하여 각각에 동작을 위임하는 방식으로 구현할 수도 있다.
```cpp
struct Machine : IMachine {
    IPrinter& printer;
    IScanner& scanner;

    Machine(IPrinter& printer, IScanner& scanner) : printer{printer}, scanner{scanner} {}

    void print(vector<Document*> docs) override {
        printer.print(docs);
    }

    void scan(vector<Document*> docs) override {
        scanner.scan(docs);
    }
};
```