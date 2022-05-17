# About
<b>리스코프 치환 원칙(Liskov substitution principle(LSP))</b>란 <b>"상위 타입의 객체를 하위 타입의 객체로 치환해도 상위 타입을 사용하는 프로그램은 정상적으로 동작해야 한다."는 원칙이다.</b><br>

리스코프 치환 원칙은 상속의 규정이며 치환 가능성이 조금이라도 위배된다면 아키텍쳐의 오염으로 번질 수 있다. 또한 이 원칙을 개방-폐쇄 원칙을 위반하지 않게 해주는 원칙이라고 설명하기도 한다.

# Example
아래는 직사각형 클래스이다. 이 클래스는 가로/세로 길이에 대한 `get/set` 및 면적 계산을 위한 멤버 함수를 가진다.
```cpp
class Rectangle {
protected:
    int width, height;

public:
    Rectangle(const int width, const int height) : width{width}, height{height} {}

    int get_width() const { return width; }
    int get_height() const { return height; }

    virtual void set_width(const int width) { this->width = width; }
    virtual void set_height(const int height) { this->height = height; }

    int area() const { return width * height; }
};
```
<br>이제 직사각형의 특별한 경우인 정사각형을 만든다고 가정한다. <b>이 객체는 가로/세로, `get/set` 멤버 함수를 모두 오버라이딩한다.</b>
```cpp
class Square : public Rectangle {
public:
    Square(int size) : Rectangle(size, size) {}
    
    void set_width(const int width) override {
        this->width = height = width;
    }
    void set_height(const int height) override {
        this->height = width = height;
    }
};
```
<br>하지만 이러한 접근 방법은 문제를 일으킨다. 이 객체를 그 부모인 `Rectangle` 객체로서 접근하면 의도치 않은 상황이 생긴다.
```cpp
void process(Rectangle& r) {
    int w = r.get_width();
    r.set_height(10);

    cout << "expected area = " << (w * 10) << ", got " << r.area() << endl;
}
```
<br>가로 길이를 가져오고 세로를 10으로 설정하고, 가져온 가로 길이에 상수 10을 곱하여 넓이를 구하고 있다.<br>
<br>하지만, `Square` 객체를 인자로 하여 이 함수를 호출하면 엉뚱한 넓이가 계산된다.
```cpp
Square s{5};
process(s); // 기대 값 = 50, 구해진 값 = 25
```
<br>위 예제처럼, <b>LSP를 준수하지 않으면 파생된 서브 클래스 `Square`를 그 부모 클래스 `Rectangle` 타입으로 활용할 때 당장은 괜찮을 수 있어도 나중에 문제가 발견될 수 있다.</b>