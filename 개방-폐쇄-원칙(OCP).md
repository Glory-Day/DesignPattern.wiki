# About
<b>개방-폐쇄 원칙(Open-Closed Principal, OCP)</b>란 <b>"확장에는 열려있지만 수정에는 닫혀있다."</b>는 원칙이다.
<br>쉽게 말하자면, <b>"기능을 변경하거나 확장할 수 있으면서 그 기능을 사용하는 코드는 수정하지 않는다."</b>는 뜻이다.

개방-폐쇄 원칙은 <b>유연함</b>에 관련된 원칙이다. <b>핵심은 변화하는 부분을 추상화함으로써 기존 코드를 수정하지 않고도, 확장을 할 수 있게 만든다.<b><br><br>
<b>이는 하나의 변화가 다른 곳에도 연쇄적으로 변화를 일으키는 것을 방지하는 역할도 한다.</b>

# Example
데이터베이스에 어떤 제품군에 대한 정보가 저장되어 있다고 가정한다. 개별 제품은 서로 다른 색상과 크기를 가지며 아래와 같이 정의된다.
```cpp
enum class Color { Red,Green,Blue };
enum class Size { Small,Medium,Large };

struct Product {
    string name;
    Color color;
    Size size;
};
```
<br>이제 주어진 제품 집합을 조건에 따라 필터링하는 기능을 만들고 싶다고 한다. 다음과 같이 어떤 필터가 조건에 합치하는 제품들의 집합을 가지도록 구현할 수 있다.
```cpp
struct ProductFilter {
    typedef vector<Product*> Items;
};
```
<br>이제 필터링 조건으로 색상을 기준으로 삼는 필터를 만들려고 한다고 가정한다. 색상만을 기준으로 제품을 구분하는 멤버 함수를 아래와 같이 정의할 수 있다.
```cpp
ProductFilter::Items ProductFilter::by_color(Items items, Color color) {
    Items result;

    for (auto& i: items) {
        if (i->color == color) {
            result.push_back(i);
        }
    }
    
    return result;
}
```
<br>이렇게 색상을 기준으로 필터링하는 접근방법은 잘 동작하고 나쁘지 않다. <b>하지만 배포하고 시간이 흐른 뒤, 크기를 기준으로 한 필터링 기능도 구현해 달라는 요구 사항이 들어올 수 있다.</b><br><br>
그 요구 사항을 구현하기 위해 `ProductFilter.cpp` 파일을 찾아서 다음과 같은 코드를 추가하고 다시 컴파일한다.
```cpp
ProductFilter::Items ProductFilter::by_size(Items items, Size size) {
    Items result;

    for (auto& i: items) {
        if (i->size == size) {
            result.push_back(i);
        }
    }
    
    return result;
}
```
<br>또 다시 사용자가 다른 요구 사항을 전달했다고 가정한다. <b>이번에는 색상과 크기를 모두 지정하여 필터링하길 원한다.</b> 아래와 같이 함수를 추가한다.
```cpp
ProductFilter::Items ProductFilter::by_color_and_size(Items items, Color color, Size size) {
    Items result;

    for (auto& i: items) {
        if (i->size == size && i->color == color) {
            result.push_back(i);
        }
    }
    
    return result;
}
```
<br>위의 예에서 <b>기존의 코드 수정 없이(이미 고객에게 배포된 잘 동작하던 코드를 다시 컴파일 필요 없이) 필터링을 확장할 수 있는 방법이 필요하다.</b><br>
<br>필터링 절차를 개념적으로 두 개의 부분로 나누어야 한다(SRP 원칙을 적용한다). 첫 번째는 `필터`이고(항복 집합을 넘겨받아 그 일부를 반환), 다른 하나는 `명세`이다(데이터 항목을 구분하기 위한 조건의 정의).<br>
<br>`명세`는 다음과 같이 매우 단순하게 정의할 수 있다.
```cpp
template <typename T> struct Specification {
    virtual bool is_satisfied(T* item) = 0;
};
```
<br>위 코드에서, 타입 `T`는 임의로 선택할 수 있다. <b>이 부분이 전체적인 접근 방법을 재사용 가능하게 만든다.</b><br>
<br>다음으로 `Specification<T>`에 기반하여 필터링을 수행할 방법이 필요하다. 이를 위해 다음과 같이 `Filter<T>`를 정의한다.
```cpp
template <typename T> struct Filter {
    virtual vector<T*> filter(vector<T*> items, Specification<T>& spec) = 0;
};
```
<br>동일하게 `filter`라는 이름의 함수를 만든다. 이 함수는 전체 항목 집합과 명세를 인자로 받아, 명세에 합치되는 항목을 반환한다.<br>
<br>이러한 준비를 기반으로 하면 다음과 같이 개선된 필터를 쉽게 구현할 수 있다.
```cpp
struct BetterFilter : Filter<Product> {
    vector<Product*> filter(vector<Product*> items, Specification<Product>& spec) override {
        vector<Product*> result;

        for (auto& p: items) {
            if (spec.is_satisfied(p)) {
                result.push_back(p);
            }
        }

        return result;
    }
};
```
<br>인자로 전달되는 `Specification<T>`는 타입이 강하게 규정된(가능한 필터 명세 개수가 제한된) `std::function`이라고 볼 수 있다.<br>
<br>아래는 색상 필터에 대한 명세 `ColorSpecification`의 작성 예이다.
```cpp
struct ColorSpecification : Specification<Product> {
    Color color;

    explicit ColorSpecification(const Color color) : color{color} {}

    bool is_satified(Product* item) override {
        return item->color == color;
    }
};
```
<br>이러한 명세를 활용하면 주어진 제품 목록을 다음과 같이 필터링할 수 있다.
```cpp
Product apple { "Apple",Color::Green,Size::Small };
Product tree { "Tree",Color::Green,Size::Large };
Product house { "House",Color::Blue,Size::Large };

vector<Product*> all { &apple,&tree,&house };

BetterFilter bf;
ColorSpecification green(Color::Green);

auto green_things = bf.filter(all, green);
for (auto& x: green_things) {
    cout << x->name << "is green" << endl;
}
```
<br>위의 코드는 `사과`와 `나무`를 같은 초록색 제품으로 필터링한다. <b>이러한 방식에서 크기과 색상을 동시에 필터링 조건으로 하는 경우는 복합 명세를 만들어 해결한다.</b><br>
<br>예를 들어 AND 논리 연산으로 명세를 조합해야 한다면 다음과 같은 복합 명세를 정의하여 이용한다.
```cpp
struct AndSpecification : Specification<T> {
    Specification<T>& first;
    Specification<T>& second;

    AndSpecification(Specification<T>& first, Specification<T>& second) : first{first}, second{second} {}

    bool is_satified(Product* item) override {
        return first.is_satified(item) && second.is_satified(item);
    }
};
```
<br><b>단순한 `Specification`을 연결하여 복합 조건을 얼마든지 만들 수 있다.</b> 앞서 만든 `green` 명세를 재활용하고 위의 AND 복합 명세를 이용하면 `큰 크기`를 추가 조건으로 넣을 수 있다.
```cpp
SizeSpecification large(Size::Large);
ColorSpecification green(Color::green);
AndSpecification<Product> green_and_large { large,green };

auto big_green_things = bf.filter(all, green_and_large);
for (auto& x: big_green_things) {
    cout << x->name << "is large and green" << endl;
}
```
<br>연산자 오버로딩을 이용하면 훨씬 더 단순해진다.
```cpp
template <typename T> struct Specification {
    virtual bool is_satisfied(T* item) = 0;

    AndSpecification<T> operator &&(Specification&& other) {
        return AndSpecification<T>(*this, other);
    }
};
```
<br>위 예시는 `Specification<T>`과 `Filter<T>`를 만들었기 때문에 <b>인터페이스 자체에는 전혀 손을 대지 아니하고도 이들 인터페이스의 구현을 통해 새로운 필터링 방식을 추가할 수 있다.</b>