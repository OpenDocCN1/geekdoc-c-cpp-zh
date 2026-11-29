

- 容器的 initializer-list 构造函数可以是 explicit 也可以不是。
- 初始化列表中元素类型的构造函数可以是 explicit 也可以不是。

对于 vector<vector<double>>，我们可以看到直接初始化与复制初始化区别应用于元素的情况。例如：

```
vector<vector<double>> vs = {
    {10,11,12,13,14},    // OK: vector of five elements
    {10},                // OK: vector of one element
    10,                  // error: vector<double>(int) is explicit
    vector<double>{10,11,12,13}, // OK: vector of five elements
    vector<double>{10},  // OK: vector of one element with value 10.0
    vector<double>(10),  // OK: vector of 10 elements with value 0.0
};
```

一个容器有些构造函数是 explicit 的，有些不是。标准库 vector 就是一个例子。例如，std::vector<int>(int) 是 explicit 的，但 std::vector<int>(initializer_list<int>) 不是：

```
vector<double> v1(7);   // OK: v1 has 7 elements; note: uses () rather than {}
vector<double> v2 = 9;  // error: no conversion from int to vector

void f(const vector<double>&);
void g()
{
    v1 = 9;             // error: no conversion from int to vector
    f(9);               // error: no conversion from int to vector
}
```

将 () 替换为 {} 后得到：

```
vector<double> v1 {7};  // OK: v1 has one element (with the value 7)
vector<double> v2 = {9}; // OK: v2 has one element (with the value 9)

void f(const vector<double>&);
void g()
{
    v1 = {9};           // OK: v1 now has one element (with the value 9)
    f({9});             // OK: f is called with the list {9}
}
```

显然，结果截然不同。

这个示例经过精心设计，以展示最令人困惑的情况。请注意，表面上的歧义（在人类读者眼中，但编译器眼中不是）不会在较长的列表中出现。例如：

```
vector<double> v1 {7,8,9};   // OK: v1 has three elements with values {7,8,9}
vector<double> v2 = {9,8,7}; // OK: v2 has three elements with values {9,8,7}
```

```
void f(const vector<double>&);
void g()
{
    v1 = {9,10,11}; // OK: v1 now has three elements with values {9,10,11}
    f({9,8,7,6,5,4}); // OK: f is called with the list {9,8,7,6,5,4}
}
```

同样，潜在的歧义不会出现在非整型元素的列表中：

```
vector<string> v1 {"Anya"}; // OK: v1 has one element (with the value "Anya")
vector<string> v2 = {"Courtney"}; // OK: v2 has one element (with the value "Courtney")
void f(const vector<string>&);
void g()
{
    v1 = {"Gavin"}; // OK: v1 now has one element (with the value "Gavin")
    f({"Norah"}); // OK: f is called with the list {"Norah"}
}
```

## 17.4 成员和基类初始化

构造函数可以建立不变式并获取资源。通常，它们通过初始化类成员和基类来实现这一点。

### 17.4.1 成员初始化

考虑一个可能用于保存小型组织信息的类：

```
class Club {
    string name;
    vector<string> members;
    vector<string> officers;
    Date founded;
    // ...
    Club(const string& n, Date fd);
};
```

Club 的构造函数以俱乐部名称和成立日期作为参数。成员构造函数的参数在包含类的构造函数定义中通过成员初始化列表指定。例如：

```
Club::Club(const string& n, Date fd)
: name(n), members{}, officers{}, founded(fd)
{
    // ...
}
```

成员初始化列表以冒号开头，各个成员初始化器之间用逗号分隔。

成员的构造函数在包含类的自身构造函数体执行之前被调用（§17.2.3）。构造函数的调用顺序是成员在类中声明的顺序，而不是它们在初始化列表中出现的顺序。为了避免混淆，最好按照成员声明顺序指定初始化器。如果顺序不对，希望编译器能发出警告。成员析构函数在类自身析构函数体执行之后，按构造顺序的逆序被调用。

如果成员构造函数不需要参数，则该成员无需在成员初始化列表中提及。例如：

```
Club::Club(const string& n, Date fd)
    : name(n), founded(fd)
{
    // ...
}
```

此构造函数与前一版本等效。在两种情况下，Club::officers 和 Club::members 都被初始化为一个没有元素的 vector。

通常明确初始化成员是个好主意。请注意，内置类型的“隐式初始化”成员将保持未初始化状态（§17.3.1）。

构造函数可以初始化其类的成员以及成员和基类，但不能初始化其成员或基类的成员或基类。例如：

```
struct B { B(int); ... };
struct BB : B { ... };
struct BBB : BB {
    BBB(int i) : B(i) { }; // Error: trying to initialize base's base
    // ...
};
```

### 17.4.1.1 成员初始化和赋值

对于初始化含义与赋值不同的类型，成员初始化器是必不可少的。例如：

```
class X {
    const int i;
    Club c1;
    Club& rc;
    // ...
    X(int ii, const string& n, Date d, Club& c) : i(ii), c1(n,d), rc(c) { }
};
```

引用成员或 const 成员必须被初始化（§7.5、§7.7、§17.3.3）。然而，对于大多数类型，程序员可以在使用初始化器和使用赋值之间进行选择。在这种情况下，我通常更喜欢使用成员初始化语法，以明确正在进行初始化。通常，与使用赋值相比，使用初始化语法还具有效率优势。例如：

```
class Person {
    string name;
    string address;
    // ...
    Person(const Person&);
    Person(const string& n, const string& a);
};
```

```
Person::Person(const string& n, const string& a)
    : name(n)
{
    address = a;
}
```

这里 name 用 n 的副本进行初始化。另一方面，`address` 首先被初始化为空字符串，然后将 `a` 的副本赋值给它。

### 17.4.2 基类初始化器

派生类的基类以与非数据成员相同的方式进行初始化。也就是说，如果基类需要初始化器，则必须在构造函数中作为基类初始化器提供。如果需要，我们可以显式指定默认构造。例如：

```
class B1 { B1(); };     // has default constructor
class B2 { B2(int); };  // no default constructor
```

```
struct D1 : B1, B2 {
    D1(int i) : B1(i), B2(i) {}
};
```

```
struct D2 : B1, B2 {
    D2(int i) : B2(i) {}    // B1() is used implicitly
};
```

```
struct D1 : B1, B2 {
    D1(int i) {}            // error: B2 requires an int initializer
};
```

与成员一样，初始化顺序是声明顺序，建议按该顺序指定基类初始化器。基类在成员之前初始化，在成员之后销毁（§17.2.3）。

### 17.4.3 委托构造函数

如果希望两个构造函数执行相同的操作，可以重复自己，或者定义一个“init() 函数”来执行共同操作。这两种“解决方案”都很常见（因为旧版 C++ 没有提供更好的选择）。例如：

```
class X {
    int a;
    void validate(int x) { if (0<x && x<=max) a=x; else throw Bad_X(x); }
    public:
    X(int x) { validate(x); }
    X() { validate(42); }
    X(string s) { int x = to_int(s); validate(x); } // §25.2.5.1
    ... ...
};
```

冗长会阻碍可读性，重复容易出错。两者都会妨碍可维护性。

替代方案是用另一个构造函数来定义一个构造函数：

```
class X {
    int a;
    public:
    X(int x) { if (0<x && x<=max) a=x; else throw Bad_X(x); }
    X() :X(42) { }
    X(string s) :X(to_int(s)) { } // §25.2.5.1
    ... ...
};
```

也就是说，使用类自身名称（其构造函数名称）的成员样式初始化器会在构造过程中调用另一个构造函数。这样的构造函数称为委托构造函数（有时也称为转发构造函数）。

不能既委托又显式初始化成员。例如：

```
class X {
    int a;
    public:
    X(int x) { if (0<x && x<=max) a=x; else throw Bad_X(x); }
    X():X(42), a(56) { } // error
    ... ...
};
```

在构造函数的成员和基类初始化列表中通过调用另一个构造函数进行委托，与在构造函数体中显式调用构造函数截然不同。考虑：

```
class X {
    int a;
    public:
    X(int x) { if (0<x && x<=max) a=x; else throw Bad_X(x); }
    X() {X(42); } // likely error
    ... ...
};
```

{X(42)} 仅仅创建一个新的无名对象（临时对象）而不做任何处理。这种用法大多是 bug。希望编译器能发出警告。

对象在其构造函数完成之前不被视为已构造（§6.4.2）。使用委托构造函数时，对象在委托构造函数完成之前不被视为已构造——仅仅完成被委托的构造函数是不够的。析构函数不会被

