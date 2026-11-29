

```cpp
mycontainer (T arg)
{element=arg;}
T increase () {return ++element;}
};
```

```cpp
// class template specialization:
template <>
class mycontainer <char> {
char element;
public:
mycontainer (char arg)
{element=arg;}
char uppercase ()
{
if ((element>='a')&&
(element<='z'))
element+='A'-'a';
return element;
}
};
```

```cpp
int main () {
mycontainer<int> myint (7);
mycontainer<char> mychar ('j');
cout << myint.increase() <<
endl;
cout << mychar.uppercase() <<
endl;
return 0;
}
```

这是类模板特化中使用的语法：

```
template <> class mycontainer <char> {
... };
```

首先，请注意，我们在类模板名称前加上一个空的 template<> 参数列表。这是为了显式地将其声明为模板特化。

但比这个前缀更重要的是，类模板名称后面的 <char> 特化参数。这个特化参数本身标识了我们要为其声明模板类特化的类型（char）。请注意泛型类模板和特化之间的区别：

```
template <class T> class mycontainer {
... };
template <> class mycontainer <char> {
... };
```

第一行是泛型模板，第二行是特化。

当我们为模板类声明特化时，还必须定义其所有成员，包括那些与泛型模板类完全相同的成员，因为从泛型模板到特化不存在成员“继承”。

## 模板的非类型参数

除了由 class 或 typename 关键字修饰、表示类型的模板参数外，模板还可以拥有常规类型的参数，类似于函数中的参数。例如，请看这个用于存储元素序列的类模板：

```cpp
// sequence template
#include <iostream>
using namespace std;
template <class T, int N>
class mysequence {
T memblock [N];
```

```cpp
public:
void setmember (int x, T value);
T getmember (int x);
};
```

```cpp
template <class T, int N>
void mysequence<T,N>::setmember (int x,
T value)
{
memblock[x]=value;
}
```

```cpp
template <class T, int N>
T mysequence<T,N>::getmember
(int x) {
return memblock[x];
}
```

```cpp
int main () {
mysequence <int,5> myints;
mysequence <double,5> myfloats;
myints.setmember (0,100);
myfloats.setmember (3,3.1416);
cout << myints.getmember(0) <<
'\n';
cout << myfloats.getmember(3) <<
'\n';
return 0;
}
```

也可以为类模板参数设置默认值或类型。例如，如果之前的类模板定义如下：

```cpp
template <class T=char, int N=10> class
mysequence {...};
```

我们可以通过声明来使用默认模板参数创建对象：

```cpp
mysequence<>
myseq;
```

这相当于：

```cpp
mysequence<char,10>
myseq;
```

## 模板与多文件项目

从编译器的角度来看，模板不是普通的函数或类。它们是按需编译的，这意味着模板函数的代码在需要使用特定模板参数进行实例化之前不会被编译。在那一刻，当需要实例化时，编译器会根据模板为这些参数生成一个专门的函数。

随着项目的增长，通常将程序的代码拆分到不同的源代码文件中。在这些情况下，接口和实现通常是分开的。以函数库为例，接口通常由所有可调用函数的原型声明组成。这些通常在带有 .h 扩展名的“头文件”中声明，而实现（这些函数的定义）则在包含 C++ 代码的独立文件中。

由于模板在需要时才编译，这对多文件项目强加了一项限制：模板类或函数的实现（定义）必须与其声明在同一文件中。这意味着我们不能将接口分离到单独的头文件中，并且必须在任何使用模板的文件中同时包含接口和实现。

由于在需要时实例化模板之前不会生成任何代码，编译器已准备好允许在项目中多次包含同一模板文件（其中包含声明和定义），而无需

## 命名空间

命名空间允许将类、对象和函数等实体按名称分组。这样，全局作用域可以被划分为“子作用域”，每个子作用域都有自己的名称。

命名空间的格式如下：

```
namespace identifier
{
entities
}
```

其中 identifier 是任何有效的标识符，entities 是包含在命名空间内的类、对象和函数的集合。例如：

```
namespace
myNamespace
{
int a, b;
}
```

在这种情况下，变量 a 和 b 是在名为 myNamespace 的命名空间内声明的普通变量。为了从 myNamespace 命名空间外部访问这些变量，我们必须使用作用域运算符 ::。例如，要从 myNamespace 外部访问前面的变量，可以写：

```
myNamespace::a
myNamespace::b
```

命名空间的功能在存在全局对象或函数可能与另一个使用相同标识符的情况（从而导致重定义错误）时尤其有用。例如：

```cpp
// namespaces
#include <iostream>
using namespace std;
namespace first
{
int var = 5;
}
namespace second
{
double var = 3.1416;
}
int main () {
cout << first::var << endl;
cout << second::var << endl;
return 0;
}
```

在这种情况下，有两个同名的全局变量：var。一个定义在命名空间 first 中，另一个在 second 中。得益于命名空间，不会发生重定义错误。

```
5
3.1416
```

## using

关键字 using 用于将命名空间中的名称引入当前声明区域。例如：

```cpp
// using
#include <iostream>
using namespace std;
namespace first
{
 int x = 5;
 int y = 10;
}
namespace second
{
 double x = 3.1416;
 double y = 2.7183;
}
int main () {
 using first::x;
 using second::y;
 cout << x << endl;
 cout << y << endl;
 cout << first::y << endl;
 cout << second::x << endl;
 return 0;
}
```

请注意，在这段代码中，x（没有任何名称限定符）指的是 first::x，而 y 指的是 second::y，这正是我们的 using 声明所指定的。我们仍然可以使用它们的完全限定名访问 first::y 和 second::x。

关键字 using 还可以作为指令用于引入整个命名空间：

```cpp
// using
#include <iostream>
using namespace std;
namespace first
{
int x = 5;
int y = 10;
}
namespace second
{
double x = 3.1416;
double y = 2.7183;
}
int main () {
using namespace first;
cout << x << endl;
cout << y << endl;
cout << second::x << endl;
cout << second::y << endl;
return 0;
}
```

在这种情况下，由于我们声明了使用命名空间 first，所有不带名称限定符的 x 和 y 的直接使用都指的是命名空间 first 中的声明。

```
10
3.1416
2.7183
```

using 和 using namespace 的有效性仅限于它们所在的块，或者如果直接在全局作用域中使用，则为整个代码。例如，如果我们打算先使用一个命名空间的对象，然后再使用另一个命名空间的对象，可以这样做：

```cpp
// using namespaces example
#include <iostream>
using namespace std;
namespace first
{
int x = 5;
}
namespace second
{
double x = 3.1416;
}
int main ()
{
using namespace first;
cout << x << endl;
{
using namespace second;
cout << x << endl;
}
return 0;
}
```

