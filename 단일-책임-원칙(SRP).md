# About
<b>단일 책임 원칙(Single Responsibility Principle, SRP)</b>란, <b>"하나의 객체는 반드시 하나의 동작만의 책임을 갖는다"</b>는 원칙이다.<br><br>
클래스가 여러 책임을 갖게 되면 그 클래스는 각 책임마다 변경되는 이유가 발생하기 때문에 클래스가 한 개의 이유로만 변경되려면 클래스는 한 개의 책임만을 가져야한다.<br>
위의 이유로 이 원칙을 다른 말로 <b>"클래스를 변경하려는 이유는 단 한 개여야한다."</b>고도 표현한다.

# Example
아이디어가 생각날 때마다 기록해 두는 메모장을 만들기로 했다고 가정한다. 이 메모장에는 제목 하나에 여러 항목이 저장될 수 있을 것이다. 이러한 기능은 다음과 같이 모델링 할 수 있다.
```Cpp
struct Journal {
    string title;
    vector<string> entries;

    explicit Journal(const string& title) : title{title} {}
};
```
<br>이제 메모장의 각 항목이 기입된 순서대로 저장되게 하는 기능을 만들 수 있다.
```Cpp
void Journal::add(const string& entry) {
    static int count = 1;
    entries.push_back(boost::lexical_cast<string>(count++) + ": " + entry);
}
```
<br>이제 다음과 같이 메모장을 이용할 수 있다.
```Cpp
Journal j{"Dear Diary"};
j.add("I cried today");
j.add("I ate a bug");
```
<br>이 함수가 `Journal` 클래스에 포함되는 것은 매우 자연스럽고 상식적이다. <b>왜냐하면 각 항목을 기록할 수 있게 하고 관리할 책임이 메모장에 있기 때문이다.</b><br><br>
이제 메모장에 영구적으로 파일에 저장하는 기능을 만들기로 했다고 가정한다. 그러면 코드를 다음과 같이 `Journal` 클래스에 추가할 수 있다.
```cpp
void Journal::save(const string& filename) {
    ofstream ofs(filename);
    for (auto& s: entries) {
        ofs << s << endl;
    }
}
```
<br>이러한 방식에는 문제가 있다. 메모장의 책임은 메모항목들을 기입/관리하는 것이지 디스크에 쓰는 것이 아니다. <b>만약 디스크에 파일을 쓰는 기능을 데이터의 기입/관리를 담당하는 클래스가 함깨 책임지도록 한다면 데이터 저장 방식이 바뀔 때마다 그러한 클래스들을 일일이 모두 수정해야 한다.</b><br><br>

따라서 이 예에서의 파일 저장 기능은 메모장과 별도로 취급하여 아래와 같이 별도의 클래스로 만드는 것이 바람직하다.
```cpp
struct PresistenceManager {
    static void save(const Journal& j, const string& filename) {
        ofstream ofs(filename);
        for (auto& s: entries) {
            ofs << s << endl;
        }
    }
};
```


