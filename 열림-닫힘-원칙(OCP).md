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
<br>이렇게 색상을 기준으로 필터링하는 접근방법은 잘 동작하고 나쁘지 않다. <b>하지만 배포하고 시간이 흐른 뒤, 크기를 기준으로 한 필터링 기능도 구현해 달라는 요구 사항이 들어올 수 있다.</b><br>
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
for (auto& x: green_thing) {
    cout << x->name << "is green" << endl;
}
```