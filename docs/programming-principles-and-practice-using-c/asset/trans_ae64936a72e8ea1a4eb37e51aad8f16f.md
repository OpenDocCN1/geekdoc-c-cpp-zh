

更重要的是，有些程序根本不允许使用自由存储。这类程序通常是嵌入式系统程序和/或安全关键程序（参见第25章）。在这些程序中，array为我们提供了vector的许多优势，同时不违反一项关键限制（不使用自由存储）。

让我们换个角度思考：不是“为什么我们不能直接使用vector？”，而是“为什么不直接使用内置数组？”正如我们在§18.5中看到的，数组的行为可能相当糟糕：它们不知道自己的大小，稍有触发就会转换为指针，它们不能正确复制；array没有这些问题。例如：

```cpp
double* p = ad;        // error: no implicit conversion to pointer
double* q = ad.data(); // OK: explicit conversion
```

```cpp
template<class C> void printout(const C& c)
{
    for (int i = 0; i<c.size(); ++i) cout << c[i] << '\n';
}
```

这个printout()既可以由数组调用，也可以由vector调用：

```cpp
printout(ad);        // call with array
vector<int> vi;
// . . .
printout(vi);        // call with vector
```

这是将泛型编程应用于数据访问的一个简单示例。之所以有效，是因为array和vector使用的接口（size()和下标运算）是相同的。第20章和第21章将详细探讨这种编程风格。

## 19.3.5 模板参数推导

对于类模板，你在创建特定类的对象时指定模板参数。例如：

```cpp
array<char,1024> buf;        // for buf, T is char and N is 1024
array<double,10> b2;         // for b2, T is double and N is 10
```

对于函数模板，编译器通常从函数参数推导模板参数。例如：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_693_0.png)

```cpp
template<class T, int N> void fill(array<T,N>& b, const T& val)
{
    for (int i = 0; i<N; ++i) b[i] = val;
}
```

```cpp
void f()
{
    fill(buf, 'x');       // for fill(), T is char and N is 1024
                           // because that's what buf has
    fill(b2,0.0);         // for fill(), T is double and N is 10
                           // because that's what b2 has
}
```

从技术上讲，fill(buf,'x')是fill<char,1024>(buf,'x')的简写，fill(b2,0)是fill<double,10>(b2,0)的简写，但幸运的是，我们通常不必如此具体。编译器会为我们推断出来。

## 19.3.6 泛化vector

当我们将vector从类“double的vector”泛化为模板“T的vector”时，我们没有回顾push_back()、resize()和reserve()的定义。我们现在必须这样做，因为正如在§19.2.2和§19.2.3中定义的那样，它们对double成立的假设，并不一定对我们希望用作vector元素类型的所有类型成立：

- 当X没有默认值时，我们如何处理vector<X>？
- 我们如何确保在使用完元素后销毁它们？

我们必须解决这些问题吗？我们可以说，“不要尝试创建没有默认值的类型的vector”以及“不要以会导致问题的方式使用带有析构函数的类型的vector”。对于面向“通用用途”的设施来说，这样的限制会让用户感到恼火，并给人一种设计师没有想透问题或并不真正关心用户的印象。通常，这种怀疑是正确的，但标准库的设计者并没有让这些瑕疵保留下来。为了与标准库vector保持一致，我们必须解决这两个问题。

我们可以通过让用户指定在需要“默认值”时使用的值，来处理没有默认值的类型：

```cpp
template<class T> void vector<T>::resize(int newsize, T def = T());
```

也就是说，除非用户另有说明，否则使用T()作为默认值。例如：

```cpp
vector<double> v1;
v1.resize(100);       // add 100 copies of double(), that is, 0.0
v1.resize(200, 0.0);  // add 100 copies of 0.0 — mentioning 0.0 is redundant
v1.resize(300, 1.0);  // add 100 copies of 1.0
```

```cpp
struct No_default {
    No_default(int); // the only constructor for No_default
    // ...
};

vector<No_default> v2(10); // error: tries to make 10 No_default(s)
vector<No_default> v3;
v3.resize(100, No_default(2)); // add 100 copies of No_default(2)
v3.resize(200); // error: tries to make 100 No_default(s)
```

析构函数问题更难解决。基本上，我们需要处理一件非常尴尬的事情：一个由一些已初始化数据和一些未初始化数据组成的数据结构。到目前为止，我们一直竭力避免未初始化数据及其通常伴随的编程错误。现在——作为vector的实现者——我们必须面对这个问题，以便我们——作为vector的用户——在应用程序中不必面对它。

首先，我们需要找到一种获取和操作未初始化存储的方法。幸运的是，标准库提供了一个allocator类，它提供未初始化内存。一个稍微简化的版本如下：

```cpp
template<class T> class allocator {
public:
    // ...
    T* allocate(int n); // allocate space for n objects of type T
    void deallocate(T* p, int n); // deallocate n objects of type T starting at p

    void construct(T* p, const T& v); // construct a T with the value v in p
    void destroy(T* p); // destroy the T in p
};
```

如果你需要完整的内容，请参阅《C++程序设计语言》、<memory>（§B.1.1）或标准。然而，这里展示的内容显示了允许我们执行以下操作的四个基本操作：

- 分配足够容纳类型T对象的大小的内存，而不进行初始化
- 在未初始化空间中构造类型T的对象
- 销毁类型T的对象，从而将其空间返回到未初始化状态
- 释放足够容纳类型T对象的大小的未初始化空间

不出所料，allocator正是我们实现vector<>::reserve()所需要的。我们首先给vector添加一个allocator参数：

```cpp
template<class T, class A = allocator<T>> class vector {
  A alloc; // use allocate to handle memory for elements
  // ...
};
```

除了提供一个allocator——并且默认使用标准allocator而不是使用new——其他一切都与以前一样。作为vector的用户，我们可以忽略allocators，直到我们发现自己需要一个以某种不寻常的方式为其元素管理内存的vector。作为vector的实现者，以及试图理解基本问题和学习基本技术的学生，我们必须了解vector如何处理未初始化内存，并向其用户呈现正确构造的对象。受影响的唯一代码是直接处理内存的vector成员函数，例如vector<T>::reserve()：

```cpp
template<class T, class A>
void vector<T,A>::reserve(int newalloc)
{
  if (newalloc<=space) return; // never decrease allocation
  T* p = alloc.allocate(newalloc); // allocate new space
  for (int i=0; i<sz; ++i) alloc.construct(&p[i],elem[i]); // copy
  for (int i=0; i<sz; ++i) alloc.destroy(&elem[i]); // destroy
  alloc.deallocate(elem,space); // deallocate old space
  elem = p;
  space = newalloc;
}
```

我们通过在未初始化空间中构造副本然后销毁原件，将元素移动到新空间。我们不能使用赋值，因为对于string等类型，赋值假设目标区域已被初始化。

有了reserve()，编写vector<T,A>::push_back()就很简单了：

```cpp
template<class T, class A>
void vector<T,A>::push_back(const T& val)
{
  if (space==0) reserve(8); // start with space for 8 elements
  else if (sz==space) reserve(2*space); // get more space
  alloc.construct(&elem[sz],val); // add val at end
  ++sz; // increase the size
}
```

同样，vector<T,A>::resize()也不太困难：

```cpp
template<class T, class A>
void vector<T,A>::resize(int newsize, T val = T())
{
    reserve(newsize);
    for (int i = sz; i < newsize; ++i) alloc.construct(&elem[i], val); // construct
    for (int i = newsize; i < sz; ++i) alloc.destroy(&elem[i]); // destroy
    sz = newsize;
}
```

请注意，由于某些类型没有默认构造函数，我们再次提供提供一个值作为新元素初始值的选项。

这里的另一个新内容是，在将vector调整为更小的大小时，销毁“多余元素”。可以将析构函数视为将类型化对象转换为“原始内存”。

“操纵allocators”是相当高级且棘手的事情。在你准备成为专家之前，请不要碰它。

## 19.4 范围检查和异常

我们来看看目前为止的vector，发现（恐惧的是？）访问没有进行范围检查。operator[]的实现很简单：

```cpp
template<class T, class A> T& vector<T,A>::operator[](int n)
{
    return elem[n];
}
```

那么，考虑：

```cpp
vector<int> v(100);
v[-200] = v[200]; // oops!
int i;
cin >> i;
v[i] = 999; // maul an arbitrary memory location
```

这段代码可以编译和运行，访问不属于我们vector的内存。这可能意味着大麻烦！在实际程序中，这样的代码是不可接受的。让我们尝试改进我们的vector来解决这个问题。最简单的方法是添加一个带检查的访问操作，称为at()：

