
构造函数在任何可以构造对象的地方使用。例如：

```cpp
struct Y : X {
    X m {0}; // provide default initializer for member m
    Y(int a) : X{a}, m{a} {};
    // initialize base and member (§17.4)
    Y() : X{0} {};
    // initialize base and member
};
X g {1}; // initialize global variable
void f(int a)
{
    X def {};
    // error: no default value for X
    Y def2 {};
    // OK: use default constructor
    X* p {nullptr};
    X var {2};
    // initialize local variable
    p = new X{4};
    // initialize object on free store
    X a[] {1,2,3};
    // initialize array elements
    vector<X> v {1,2,3,4};
    // initialize vector elements
}
```

## 构造、清理、复制与移动

## 第 17 章

因此，{} 初始化有时被称为*通用*初始化：这种记法可以在任何地方使用。此外，{} 初始化是*一致的*：无论你在哪里使用 {v} 记法以值 v 初始化类型为 X 的对象，都会创建相同的值类型为 X 的对象（X{v}）。

初始化的 = 和 () 记法（§6.3.5）并非通用。例如：

```cpp
struct Y : X {
    X m;
    Y(int a) : X(a), m = a { };
    // syntax error: can't use = for member initialization
};
X g(1); // initialize global variable
void f(int a)
{
    X def(); // function returning an X (surprise!?)
    X* p {nullptr};
    X var = 2;
    // initialize local variable
    p = new X = 4;
    // syntax error: can't use = for new
    X a[](1,2,3); // error: can't use () for array initialization
    vector<X> v(1,2,3,4);
    // error: can't use () for list elements
}
```

初始化的 = 和 () 记法也不一致，但幸运的是，这方面的例子都很晦涩。如果你坚持使用 = 或 () 初始化，你就必须记住它们在哪里被允许使用，以及它们的含义是什么。

通常的重载解析规则（§12.3）适用于构造函数。例如：

```cpp
struct S {
    S(const char*);
    S(double*);
};
S s1 {"Napier"}; // S::S(const char*)
S s2 {new double{1.0}}; // S::S(double*);
S s3 {nullptr}; // ambiguous: S::S(const char*) or S::S(double*)?
```

注意，{} 初始化器记法不允许窄化（§2.2.2）。这是优先选择 {} 风格而非 () 或 = 的另一个理由。

### 17.3.2.1 由构造函数进行初始化

使用 () 记法，你可以要求在初始化中使用构造函数。也就是说，你可以确保对于一个类，你会得到由构造函数进行的初始化，而不会得到 {} 记法同样提供的逐成员初始化或初始化列表初始化（§17.3.4）。例如：

```cpp
struct S1 {
    int a,b;
    // no constructor
};

struct S2 {
    int a,b;
    S2(int a = 0, int b = 0) : a(a), b(b) {
        // constructor
    };
};

S1 x11(1,2);
// error: no constructor
S1 x12 {1,2};
// OK: memberwise initialization
S1 x13(1);
// error: no constructor
S1 x14 {1};
// OK: x14.b becomes 0
S2 x21(1,2);
// OK: use constructor
S2 x22 {1,2};
// OK: use constructor
S2 x23(1);
// OK: use constructor and one default argument
S2 x24 {1};
// OK: use constructor and one default argument
```

{} 初始化的一致使用只有在 C++11 中才成为可能，因此较老的 C++ 代码使用 () 和 = 初始化。因此，() 和 = 对你来说可能更为熟悉。然而，除了极少数需要区分“用元素列表初始化”和“用构造函数参数列表初始化”的情况外，我不知道有什么逻辑上的理由要优先选择 () 记法。例如：

```cpp
vector<int> v1 {77}; // one element with the value 77
vector<int> v2(77); // 77 elements with the default value 0
```

这个问题——以及做出选择的需要——可能出现在这样的情形中：一个带有初始化列表构造函数（§17.3.4，通常是容器）的类型，同时还拥有一个接受元素类型参数的“普通构造函数”。特别是，我们偶尔必须对整数和浮点数的 vector 使用 () 初始化，但对于字符串或指针的 vector 则永远不需要：

```cpp
vector<string> v1 {77}; // 77 elements with the default value ""
// (vector<string>(std::initializer_list<string>) doesn’t accept {77})
vector<string> v2(77); // 77 elements with the default value ""
vector<string> v3 {"Booh!"}; // one element with the value "Booh!"
vector<string> v4("Booh!"); // error: no constructor takes a string argument
vector<int*> v5 {100,0}; // 100 int*s initialized to nullptr (100 is not an int*)
vector<int*> v6 {0,0}; // 2 int*s initialized to nullptr
vector<int*> v7(0,0); // empty vector (v7.size()==0)
vector<int*> v8; // empty vector (v8.size()==0)
```

v6 和 v7 的例子只对语言律师和测试人员感兴趣。

### 17.3.3 默认构造函数

可以在没有参数的情况下调用的构造函数称为默认构造函数。默认构造函数非常常见。例如：

```cpp
class Vector {
public:
    Vector(); // default constructor: no elements
    // ...
};
```

如果没有指定参数，或者提供了空的初始化列表，就会使用默认构造函数：

```cpp
Vector v1; // OK
Vector v2 {}; // OK
```

默认参数（§12.2.5）可以使一个接受参数的构造函数变成默认构造函数。例如：

```cpp
class String {
public:
    String(const char* p = ""); // default constructor: empty string
    // ...
};

String s1; // OK
String s2 {}; // OK
```

标准库的 vector 和 string 具有这样的默认构造函数（§36.3.2，§31.3.2）。

内置类型被认为具有默认构造函数和复制构造函数。然而，对于内置类型，未初始化的非静态变量不会调用默认构造函数（§17.3）。内置类型的默认值：整数为 0，浮点类型为 0.0，指针为 nullptr。

例如：

```cpp
void f()
{
    int a0; // uninitialized
    int a1(); // function declaration (intended?)
    int a {}; // a becomes 0
    double d {}; // d becomes 0.0
    char* p {}; // p becomes nullptr
    int* p1 = new int;
    // uninitialized int
    int* p2 = new int{}; // the int is initialized to 0
}
```

内置类型的构造函数最常用于模板参数。例如：

```cpp
template<class T>
struct Handle {
    T* p;
    Handle(T* pp = new T{}) : p{pp} { }
    // ...
};

Handle<int> px; // will generate int {}
```

生成的 int 将被初始化为 0。

引用和 const 必须被初始化（§7.7，§7.5）。因此，包含这类成员的类不能被默认构造，除非程序员提供了类内成员初始化器（§17.4.4），或者定义了一个初始化它们的默认构造函数（§17.4.1）。例如：

```cpp
int glob {9};

struct X {
    const int a1 {7}; // OK
    const int a2; // error: requires a user-defined constructor
    const int& r {9}; // OK
    int& r1 {glob}; // OK
    int& r2; // error: requires a user-defined constructor
};

X x; // error: no default constructor for X
```

数组、标准库的 vector 以及类似的容器可以被声明为分配若干默认初始化的元素。在这种情况下，对于用作 vector 或数组元素类型的类，显然需要默认构造函数。例如：

```cpp
struct S1 { S1(); }; // has default constructor
struct S2 { S2(string); }; // no default constructor

S1 a1[10]; // OK: 10 default elements
S2 a2[10]; // error: cannot initialize elements
S2 a3[] { "alpha", "beta" }; // OK: two elements: S2("alpha"), S2{"beta"}

vector<S1> v1(10); // OK: 10 default elements
vector<S2> v2(10); // error: cannot initialize elements
vector<S2> v3 { "alpha", "beta" }; // OK: two elements: S2("alpha"), S2{"beta"}
vector<S2> v4(10, ""); // OK: 10 elements each initialized to S2{""}
vector<S2> v5; // OK: no elements
```

一个类什么时候应该拥有默认构造函数？一个简单化的技术性回答是“当你把它用作数组等的元素类型时”。然而，更好的问题是“对于哪些类型来说，拥有默认值是有意义的？”甚至“这个类型是否有一个我们可以‘自然地’用作默认值的‘特殊’值？”String 有空字符串“”，容器有空集合 {}，数值有零。而决定一个……的麻烦在于
