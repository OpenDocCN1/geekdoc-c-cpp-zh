

指针与引用之间的另一个重要区别在于，指针可以被重新赋值以指向不同的对象。然而，引用始终指向其初始化时所绑定的对象：

```
string s1("Nancy");
string s2("Clancy");
string& rs = s1;      // rs refers to s1
string *ps = &s1;     // ps points to s1
rs = s2;              // rs still refers to s1,
                      // but s1's value is now
                      // "Clancy"
ps = &s2;             // ps now points to s2;
                      // s1 is unchanged
```

一般而言，当你需要考虑可能没有对象可引用的情况（此时可以将指针设为null），或者需要在不同时间引用不同的事物（此时需要能够改变指针指向的位置）时，应使用指针。当你知道总会有对象可引用，并且知道一旦引用该对象后就永远不想引用其他任何东西时，应使用引用。

还有一种情况应该使用引用，即在实现某些运算符时。最常见的例子是operator[]。该运算符通常需要返回一个可以作为赋值目标的东西：

```
vector<int> v(10);    // create an int vector of size 10;
                      // vector is a template in the
                      // standard C++ library (see Item 35)
v[5] = 10;            // the target of this assignment is
                      // the return value of operator[]
```

如果operator[]返回一个指针，那么最后一条语句就必须这样写：

```
*v[5] = 10;
```

但这会让v看起来像是一个指针向量，而实际上并非如此。因此，你几乎总是希望operator[]返回一个引用。（关于这条规则的一个有趣例外，请参见第30条。）

因此，当你知道有对象可引用，并且永远不想引用其他任何东西时，引用是首选特性。在实现那些语法要求使得使用指针不合适的运算符时，引用也很合适。在所有其他情况下，请坚持使用指针。

## 第2条：优先使用C++风格的强制类型转换。

来看看这个卑微的强制类型转换。它几乎和goto一样是编程界的过街老鼠，但尽管如此，它依然存在，因为在万不得已、迫不得已的时候，强制类型转换可能是必要的。在万不得已、迫不得已的时候，强制类型转换尤其必要。

尽管如此，C风格的强制类型转换并不完美。首先，它们是相当粗糙的家伙，允许你把几乎任何类型转换成几乎任何其他类型。能够更精确地指定每个强制类型转换的目的将是件好事。例如，将指向常量对象的指针转换为指向非常量对象的指针（即仅更改对象const属性的转换）与将指向基类对象的指针转换为指向派生类对象的指针（即完全更改对象类型的转换）之间存在巨大差异。传统的C风格强制类型转换不做此类区分。（这并不令人惊讶。C风格强制类型转换是为C设计的，而不是为C++。）

强制类型转换的第二个问题是它们难以查找。从语法上讲，强制类型转换只不过是一对圆括号和一个标识符，而圆括号和标识符在C++中到处都有。这使得即使是回答最基本的强制类型转换相关问题（例如，“这个程序中是否使用了任何强制类型转换？”）也变得困难。这是因为人类读者很可能忽略强制类型转换，而grep之类的工具无法将它们与语法相似的非强制类型转换结构区分开来。

C++通过引入四个新的强制类型转换运算符（static_cast、const_cast、dynamic_cast和reinterpret_cast）来弥补C风格强制类型转换的不足。对于大多数目的，你只需要知道这些运算符：你习惯这样写的内容，

```
(type) expression
```

现在通常应该这样写：

```
static_cast<type>(expression)
```

例如，假设你想将int转换为double，以强制涉及int的表达式产生浮点值。使用C风格强制类型转换，你可以这样做：

```
int firstNumber, secondNumber;
...
double result = ((double)firstNumber)/secondNumber;
```

使用新的强制类型转换，你应该这样写：

```
double result = static_cast<double>(firstNumber)/secondNumber;
```

现在有一个对人类和程序都容易看到的强制类型转换了。

static_cast基本上与通用的C风格强制类型转换具有相同的能力和含义。它也有相同的限制。例如，你不能使用static_cast将struct转换为int或将double转换为指针，这与使用C风格强制类型转换一样不可行。此外，static_cast无法从表达式中移除const属性，因为另一个新的强制类型转换const_cast正是专门为此设计的。

其他新的C++强制类型转换用于更受限的目的。const_cast用于移除表达式的const或volatile属性。通过使用const_cast，你强调（对人类和编译器而言）你希望通过强制类型转换更改的唯一事物是某物的const或volatile属性。编译器会强制执行此含义。如果你尝试将const_cast用于修改表达式的const或volatile属性以外的任何事情，你的强制类型转换将被拒绝。以下是一些示例：

```
class Widget { ... };
class SpecialWidget: public Widget { ... };
void update(SpecialWidget *psw);
SpecialWidget sw;
const SpecialWidget& csw = sw; // sw is a non-const object,
                               // but csw is a reference to
                               // it as a const object
update(&csw); // error! can't pass a const
              // SpecialWidget* to a function
              // taking a SpecialWidget*
update(const_cast<SpecialWidget*>(&csw));
// fine, the constness of &csw is
// explicitly cast away (and
// csw – and sw – may now be
// changed inside update)
update((SpecialWidget*)&csw);
// same as above, but using a
// harder-to-recognize C-style cast
Widget *pw = new SpecialWidget;
update(pw); // error! pw's type is Widget*, but
            // update takes a SpecialWidget*
update(const_cast<SpecialWidget*>(pw));
// error! const_cast can be used only
// to affect constness or volatileness,
// never to cast down the inheritance
// hierarchy
```

const_cast最常见的用途是移除对象的const属性。

第二种专用的强制类型转换是dynamic_cast，用于在继承层次结构中执行安全的向下或横向强制类型转换。也就是说，你使用dynamic_cast将指向基类对象的指针或引用转换为指向派生类或同级基类对象的指针或引用，以便你可以确定转换是否成功。失败的转换通过空指针（转换指针时）或异常（转换引用时）来指示：

```cpp
Widget *pw;
...
update(dynamic_cast<SpecialWidget*>(pw));
     // fine, passes to update a pointer
     // to the SpecialWidget pw points to
     // if pw really points to one,
     // otherwise passes the null pointer
```

```cpp
void updateViaRef(SpecialWidget& rsw);
updateViaRef(dynamic_cast<SpecialWidget&>(*pw));
     // fine, passes to updateViaRef the
     // SpecialWidget pw points to if pw
     // really points to one, otherwise
     // throws an exception
```

dynamic_cast仅限于帮助你在继承层次结构中导航。它们不能应用于缺乏虚函数的类型（另请参见第24条），也不能移除const属性：

```cpp
int firstNumber, secondNumber;
...
double result = dynamic_cast<double>(firstNumber)/secondNumber;
     // error! int has no virtual functions
```

```cpp
const SpecialWidget sw;
...
update(dynamic_cast<SpecialWidget*>(&sw));
     // error! dynamic_cast can't cast
     // away constness
```

如果你想对不涉及继承的类型执行强制类型转换，你可能需要static_cast。要移除const属性，你总是需要const_cast。

四种新强制类型转换形式中的最后一种是reinterpret_cast。该运算符用于执行结果几乎总是由实现定义的类型转换。因此，reinterpret_cast很少可移植。

