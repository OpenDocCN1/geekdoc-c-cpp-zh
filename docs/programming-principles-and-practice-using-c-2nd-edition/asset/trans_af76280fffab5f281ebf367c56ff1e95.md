

从技术上讲，fill(buf,'x') 是 fill<char,1024>(buf,'x') 的简写，fill(b2,0) 是 fill<double,10>(b2,0) 的简写，但幸运的是我们通常不必如此具体。编译器会为我们推断出来。

## 19.3.7 泛化 vector

当我们将 vector 从一个类“double 的 vector”泛化为一个模板“T 的 vector”时，我们没有审查 push_back()、resize() 和 reserve() 的定义。现在我们必须这样做，因为正如它们在 §19.2.2 和 §19.2.3 中定义的那样，它们对 double 成立的假设，并不一定对所有我们希望用作 vector 元素类型的类型成立：

- 当 X 没有默认值时，我们如何处理 vector<X>？
- 我们如何确保在使用完元素后将其销毁？

我们必须解决这些问题吗？我们可以说，“不要尝试创建没有默认值的类型的 vector”以及“不要以会导致问题的方式使用带有析构函数的类型的 vector。”对于面向“通用用途”的设施来说，这样的限制会让用户感到恼火，并给人一种设计师没有彻底思考问题或并不真正关心用户的印象。通常，这种猜疑是正确的，但标准库的设计者并没有让这些瑕疵保留下来。为了与标准库 vector 保持一致，我们必须解决这两个问题。

我们可以通过让用户指定在需要“默认值”时要使用的值，来处理没有默认值的类型：

```cpp
template<typename T> void vector<T>::resize(int newsize, T def = T{});
```

也就是说，除非用户另有说明，否则使用 T() 作为默认值。例如：

```cpp
vector<double> v1;
v1.resize(100); // add 100 copies of double(), that is, 0.0
v1.resize(200, 0.0); // add 100 copies of 0.0 -- mentioning 0.0 is redundant
v1.resize(300, 1.0); // add 100 copies of 1.0

struct No_default {
    No_default(int); // the only constructor for No_default
    // ...
};

vector<No_default> v2(10); // error: tries to make 10 No_defaults
vector<No_default> v3;
v3.resize(100, No_default(2)); // add 100 copies of No_default(2)
v3.resize(200); // error: tries to add 100 No_default(s)
```

析构函数问题更难解决。基本上，我们需要处理一件非常尴尬的事情：一个由一些已初始化数据和一些未初始化数据组成的数据结构。到目前为止，我们一直竭力避免未初始化数据及其通常伴随的编程错误。现在——作为 vector 的实现者——我们必须面对这个问题，以便我们——作为 vector 的用户——在应用程序中不必面对它。

首先，我们需要找到一种获取和操作未初始化存储的方法。幸运的是，标准库提供了一个 allocator 类，它提供未初始化内存。一个稍微简化的版本如下：

```cpp
template<typename T> class allocator {
public:
... //
T* allocate(int n); // allocate space for n objects of type T
void deallocate(T* p, int n); // deallocate n objects of type T starting at p

void construct(T* p, const T& v); // construct a T with the value v in p
void destroy(T* p); // destroy the T in p
};
```

如果你需要完整的故事，请查看《C++ 程序设计语言》、<memory>（§B.1.1）或标准。然而，这里展示的内容显示了允许我们执行以下操作的四个基本操作：

- 分配足够容纳类型 T 对象的内存，但不进行初始化
- 在未初始化空间中构造类型 T 的对象
- 销毁类型 T 的对象，从而将其空间返回到未初始化状态
- 释放足够容纳类型 T 对象的未初始化空间

不出所料，allocator 正是我们实现 vector<T>::reserve() 所需要的。我们首先给 vector 添加一个 allocator 参数：

```cpp
template<typename T, typename A = allocator<T>> class vector {
A alloc; // use allocate to handle memory for elements
...
};
```

除了提供一个 allocator——并且默认使用标准 allocator 而不是使用 new——其他一切都与以前一样。作为 vector 的用户，我们可以忽略 allocators，直到我们发现自己需要一个以某种不寻常的方式为其元素管理内存的 vector。作为 vector 的实现者以及试图理解基本问题和学习基本技术的学生，我们必须了解 vector 如何处理未初始化内存，并向其用户呈现正确构造的对象。受影响的唯一代码是直接处理内存的 vector 成员函数，例如 vector<T>::reserve()：

```cpp
template<typename T, typename A>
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

我们通过在未初始化空间中构造副本然后销毁原件，将元素移动到新空间。我们不能使用赋值，因为对于 string 等类型，赋值假设目标区域已被初始化。有了 reserve()，编写 vector<T,A>::push_back() 就很简单了：

```cpp
template<typename T, typename A>
void vector<T,A>::push_back(const T& val)
{
    if (space==0) reserve(8); // start with space for 8 elements
    else if (sz==space) reserve(2*space); // get more space
    alloc.construct(&elem[sz],val); // add val at end
    ++sz; // increase the size
}
```

同样，vector<T,A>::resize() 也不太难：

```cpp
template<typename T, typename A>
void vector<T,A>::resize(int newsize, T val = T())
{
    reserve(newsize);
    for (int i = 0; i<newsize; ++i) alloc.construct(&elem[i],val); // construct
    for (int i = newsize; i<sz; ++i) alloc.destroy(&elem[i]); // destroy
    sz = newsize;
}
```

请注意，因为某些类型没有默认构造函数，我们再次提供提供一个值作为新元素初始值的选项。

这里的另一个新事物是，在将 vector 调整为更小的大小时，销毁“多余元素”。可以将析构函数视为将类型化对象转换为“原始内存”。

“折腾 allocators 是相当高级且棘手的事情。在你准备成为专家之前，请不要碰它。

## 19.4 范围检查和异常

我们审视目前为止的 vector，发现（恐怕？）访问没有进行范围检查。operator[] 的实现很简单：

```cpp
template<typename T, typename A> T& vector<T,A>::operator[] (int n)
{
return elem[n];
}
```

那么，考虑一下：

```cpp
vector<int> v(100);
v[-200] = v[200]; // oops!
int i;
cin>>i;
v[i] = 999; // maul an arbitrary memory location
```

这段代码可以编译和运行，访问 vector 不拥有的内存。这可能意味着大麻烦！在实际程序中，这样的代码是不可接受的。让我们尝试改进我们的 vector 来解决这个问题。最简单的方法是添加一个名为 at() 的检查访问操作：

```cpp
struct out_of_range { /* ... */ }; // class used to report range access errors
template<typename T, typename A> class vector { // ...
// ...
T& at(int n); // checked access
const T& at(int n) const; // checked access
T& operator[](int n);     // unchecked access
const T& operator[](int n) const;  // unchecked access
// ...
};
template<typename T, typename A> T& vector<T,A>::at(int n)
{
    if (n<0 || sz<=n) throw out_of_range();
    return elem[n];
}
template<typename T, typename A> T& vector<T,A>::operator[](int n)
    // as before
{
    return elem[n];
}
```

有了这个，我们可以编写：

```cpp
void print_some(vector<int>& v)
{
    int i = -1;
    while(++i<v.size() && i!=-1)
    try {
        cout << "v[" << i << "] == " << v.at(i) << "\n";
    }
    catch(out_of_range) {
        cout << "bad index: " << i << "\n";
    }
}
```

在这里，我们使用 at() 来获取经过范围检查的访问，并在发生非法访问时捕获 out_of_range。

一般思路是：当我们知道索引有效时使用 [] 下标，而当索引可能超出范围时使用 at()。

### 19.4.1 旁注：设计考虑

到目前为止，一切都好，但为什么我们不直接在 operator[]() 中添加范围检查呢？嗯，标准库 vector 提供了检查过的 at() 和未检查的 operator[]()，如这里所示。让我们尝试解释一下这如何说得通。基本上有四个论点：

