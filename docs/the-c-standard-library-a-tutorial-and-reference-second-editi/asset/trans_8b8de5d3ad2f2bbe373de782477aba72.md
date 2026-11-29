

void print (std::initializer_list<int> vals)
{
    for (auto p=vals.begin(); p!=vals.end(); ++p) {  //process a list of values
        std::cout << *p << "\n";
    }
}

print ({12,3,5,7,11,13,17});  //pass a list of values to print()

当同时存在针对特定数量参数的构造函数和初始化列表构造函数时，优先使用带有初始化列表的版本：

```cpp
class P
{
    public:
        P(int,int);
        P(std::initializer_list<int>);
};

P p(77,5);            //calls P::P(int,int)
P q(77,5);            //calls P::P(initializer_list)
P r{77,5,42};         //calls P::P(initializer_list)
P s = {77,5};         //calls P::P(initializer_list)
```

如果没有初始化列表的构造函数，则将调用接受两个 int 的构造函数来初始化 q 和 s，而 r 的初始化将无效。

由于有了初始化列表，explicit 现在也与接受多个参数的构造函数相关。因此，你现在可以禁用来自多个值的自动类型转换，这在初始化使用 = 语法时也适用：

```cpp
class P
{
    public:
        P(int a, int b) {
            ...
        }
        explicit P(int a, int b, int c) {
            ...
        }
};

P x(77,5);            //OK
P y(77,5);            //OK
P z (77,5,42);        //OK
P v = {77,5};         //OK (implicit type conversion allowed)
P w = {77,5,42};      //ERROR due to explicit (no implicit type conversion allowed)
```

```cpp
void fp(const P&);

fp({47,11});       // OK, implicit conversion of {47,11} into P
fp({47,11,3});      // ERROR due to explicit
fp(P{47,11});       // OK, explicit conversion of {47,11} into P
fp(P{47,11,3});     // OK, explicit conversion of {47,11,3} into P
```

同样，接受初始化列表的 explicit 构造函数会禁用对带有零个、一个或多个初始值的初始化列表的隐式转换。

## 3.1.4 基于范围的 for 循环

C++11 引入了一种新的 for 循环形式，它遍历给定范围、数组或集合的所有元素。这在其他编程语言中被称为*foreach*循环。一般语法如下：

```
for ( decl : coll ) {
        statement
}
```

其中，*decl* 是传递的集合 *coll* 中每个元素的声明，并针对其调用指定的语句。例如，以下代码针对传递的初始化列表中的每个值调用指定的语句，该语句将其写入标准输出 *cout* 的一行：

```
for ( int i : { 2, 3, 5, 7, 9, 13, 17, 19 } ) {
        std::cout << i << std::endl;
}
```

要将向量 *vec* 中每个元素 *elem* 乘以 3，可以按如下方式编程：

```cpp
std::vector<double> vec;
...
for ( auto& elem : vec ) {
        elem *= 3;
}
```

在这里，将 *elem* 声明为引用很重要，因为否则 *for* 循环体中的语句将作用于向量中元素的局部副本（有时这也可能有用）。这意味着，为了避免为每个元素调用拷贝构造函数和析构函数，通常应将当前元素声明为常量引用。因此，打印集合中所有元素的通用函数应按如下方式实现：

在这里，基于范围的 `for` 语句等效于以下内容：

```cpp
{
    for (auto _pos=coll.begin(); _pos != coll.end(); ++_pos ) {
        const auto& elem = *_pos;
                std::cout << elem << std::endl;
    }
}
```

一般来说，声明为基于范围的 `for` 循环

```
for ( decl : coll ) {
    statement
}
```

如果 `coll` 提供 `begin()` 和 `end()` 成员，则等效于以下内容：

```cpp
{
    for (auto _pos=coll.begin(), _end=coll.end(); _pos!=_end; ++_pos ) {
        decl = *_pos;
        statement
    }
}
```

或者，如果不匹配，则通过使用将 `coll` 作为参数的全局 `begin()` 和 `end()` 等效于以下内容：

```cpp
{
    for (auto _pos=begin(coll), _end=end(coll); _pos!=_end; ++_pos ) {
        decl = *_pos;
        statement
    }
}
```

因此，你甚至可以对初始化列表使用基于范围的 `for` 循环，因为类模板 `std::initializer_list<>` 提供了 `begin()` 和 `end()` 成员。

此外，还有一条规则允许你使用已知大小的普通 C 风格数组。例如：

```cpp
int array[] = { 1, 2, 3, 4, 5 };
```

```c
long sum=0;            // process sum of all elements
for (int x : array) {
    sum += x;
}
```

```c
for (auto elem : { sum, sum*2, sum*4 } ) {  // print some multiples of sum
    std::cout << elem << std::endl;
}
```

其输出如下：
15
30
60

请注意，当元素在 for 循环内部作为 decl 初始化时，不可能进行显式类型转换。因此，以下代码无法编译：

```cpp
class C
{
    public:
        explicit C(const std::string& s); // explicit(!) type conversion from strings
        ...
};

std::vector<std::string> vs;
for (const C& elem : vs) { // ERROR, no conversion from string to C defined
    std::cout << elem << std::endl;
}
```

## 3.1.5 移动语义和右值引用

C++11 最重要的新特性之一是对移动语义的支持。这一特性进一步践行了 C++ 避免不必要拷贝和临时对象的主要设计目标。

这一新特性非常复杂，我建议参考更详细的介绍来了解此主题，但我会尝试在此简要介绍和总结。[2](#fn-2) 请参考以下代码示例：

```cpp
void createAndInsert (std::set<X>& coll)
{
    X x; // create an object of type X
    ...
    coll.insert(x); // insert it into the passed collection
}
```

在这里，我们将一个新对象插入到集合中，该集合提供一个成员函数来创建传递元素的内部副本：

```cpp
namespace std {
    template <typename T, ...> class set {
        public:
            ... insert (const T& v); // copy value of v
            ... 
        };
    }
```

这种行为很有用，因为集合提供值语义，并能够插入临时对象或在插入后被使用和修改的对象：

```cpp
X x;
coll.insert(x); // inserts copy of x
...
coll.insert(x*x); // inserts copy of temporary rvalue
...
coll.insert(x); // inserts copy of x (although x is not used any longer)
```

然而，对于 x 的最后两次插入，最好能指定一种行为：传递的值（x*x 的结果和 x）不再由调用者使用，以便 coll 在内部可以避免创建副本，并以某种方式将它们的内容移动到其新元素中。特别是当拷贝 x 代价高昂时——例如，如果它是一个大型字符串集合——这可能会带来巨大的性能提升。

自 C++11 以来，这种行为成为可能。然而，程序员必须指定除非使用临时对象，否则可以进行移动。尽管编译器在简单情况下可能会发现这一点，但允许程序员执行此任务使该功能可以在所有逻辑上合适的情况下使用。前面的代码只需按如下方式修改：

```cpp
X x;
coll.insert(x); // inserts copy of x (OK, x is still used)
...
coll.insert(x*x); // moves (or copies) contents of temporary rvalue
...
coll.insert(std::move(x)); // moves (or copies) contents of x into coll
```

使用在 <utility> 中声明的 std::move()，x 可以被移动而不是被拷贝。然而，std::move() 并不实际执行任何移动，而只是将其参数转换为所谓的右值引用，这是一种用两个与号声明的类型：x&&。这种新类型代表右值（只能出现在赋值语句右侧的匿名临时对象），这些右值可以被移动。其契约是这是一个（临时）对象，不再需要，因此你可以窃取其内容和/或资源。

现在，集合可以提供一个重载的 insert() 版本，用于处理这些右值引用：

```cpp
namespace std {
template <typename T, ...> class set {
public:
... insert (const T& x); // for lvalues: copies the value
... insert (T&& x); // for rvalues: moves the value
...
};
}
```

> 2 此介绍基于 [Abrahams:RValues]（Dave Abrahams 友好授权）、[Becker:RValues]（Thomas Becker 友好授权），以及与 Daniel Krüger、Dietmar Kühl 和 Jens Maurer 交换的一些电子邮件。

