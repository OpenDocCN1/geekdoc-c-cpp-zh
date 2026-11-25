
```
else if (sz==space)
    reserve(2*space); // if get more space
elem[sz] = d; // add d at end
++sz; // increase the size (sz is the number of elements)
}
```

换句话说，如果没有备用空间，我们就将分配的大小加倍。在实践中，这被证明是 vector 大多数用途的一个非常好的选择，也是标准库 vector 大多数实现所采用的策略。

## 19.2.5 赋值

我们本可以用几种不同的方式定义 vector 赋值。例如，我们本可以决定，只有当涉及的两个向量具有相同数量的元素时，赋值才合法。然而，在 §18.3.2 中，我们决定 vector 赋值应当具有最一般且可以说是最明显的含义：赋值 v1=v2 之后，向量 v1 是 v2 的副本。考虑：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_708_0.png)

显然，我们需要复制元素，但备用空间怎么办？我们要“复制”末尾的“空闲空间”吗？不需要：新向量将获得元素的副本，但由于我们不知道新向量将如何使用，因此不必在末尾预留额外空间：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_708_1.png)

最简单的实现如下：

- 为副本分配内存。
- 复制元素。
- 删除旧分配。
- 将 sz、elem 和 space 设置为新值。

如下：

```
vector& vector::operator=(const vector& a)
    // like copy constructor, but we must deal with old elements
{
    double* p = new double[a.sz];     // allocate new space
    for (int i = 0; i<a.sz; ++i) p[i] = a.elem[i];  // copy elements
    delete[] elem;                    // deallocate old space
    sz = a.sz;                        // set new size
    elem = p;                         // set new elements
    return *this;                     // return self-reference
}
```

按照惯例，赋值运算符返回所赋值对象的引用。其表示法为 *this，在 §17.10 中有说明。

此实现是正确的，但仔细审视后我们会发现，进行了大量冗余的内存分配和释放。如果被赋值的向量比用于赋值的向量拥有更多元素，该怎么办？如果被赋值的向量与用于赋值的向量拥有相同数量的元素，该怎么办？在许多应用中，后一种情况非常常见。在这两种情况下，我们都可以直接将元素复制到目标向量中已有的空间里：

```
vector& vector::operator=(const vector& a)
{
    if (this==&a) return *this;       // self-assignment, no work needed

    if (a.sz<=space) {                // enough space, no need for new allocation
        for (int i = 0; i<a.sz; ++i) elem[i] = a.elem[i];  // copy elements
        sz = a.sz;
        return *this;
    }
    double* p = new double[a.sz];         // allocate new space
    for (int i = 0; i<a.sz; ++i) p[i] = a.elem[i];  // copy elements
    delete[] elem; // deallocate old space
    space = sz = a.sz; // set new size
    elem = p; // set new elements
    return *this; // return a self-reference
}
```

在此，我们首先检查自赋值（例如 v=v）；在这种情况下，我们什么都不做。该检查在逻辑上是多余的，但有时是一项重要的优化。不过，它展示了 this 指针的一个常见用法，即检查参数 a 是否与调用成员函数（此处为 operator=()）的对象是同一个对象。请自己验证，如果删除 this==&a 这一行，这段代码实际上仍然有效。a.sz<=space 的情况也仅仅是一种优化。请自己验证，如果删除 a.sz<space 的情况，这段代码实际上仍然有效。

## 19.2.6 目前为止的 vector

现在我们有了一个近乎真实的 double 向量：

```
// an almost real vector of doubles:
class vector {
/* invariant:
   if 0<=n<sz, elem[n] is element n
   sz<=space;
   if sz<space there is space for (space-sz) doubles after elem[sz-1]
*/
public:
    int sz; // the size
    double* elem; // pointer to the elements (or 0)
    int space; // number of elements plus number of free slots
public:
    vector() : sz(0), elem(nullptr), space(0) { }
    explicit vector(int s) : sz(s), elem(new double[s]), space(s)
    {
        for (int i=0; i<sz; ++i) elem[i]=0; // elements are initialized
    }
    vector(const vector&); // copy constructor
    vector& operator=(const vector&); // copy assignment
    vector(vector&&); // move constructor
    vector& operator=(vector&&); // move assignment
    ~vector() { delete[] elem; } // destructor

    double& operator[](int n) { return elem[n]; } // access: return reference
    const double& operator[](int n) const { return elem[n]; }

    int size() const { return sz; }
    int capacity() const { return space; }

    void resize(int newsize); // growth
    void push_back(double d);
    void reserve(int newalloc);
};
```

请注意它具有基本操作（§18.4）：构造函数、默认构造函数、复制操作、析构函数。它具有用于访问数据（下标运算：[ ]）和提供数据信息（size() 和 capacity()）以及控制增长（resize()、push_back() 和 reserve()）的操作。

## 19.3 模板

但我们不仅想要 double 向量：我们希望能够自由指定向量的元素类型。例如：

- vector<double>
- vector<int>
- vector<Month>
- vector<Window*> // 指向 Windows 的指针的向量
- vector<vector<Record>> // Record 向量的向量
- vector<char>

为此，我们必须了解如何定义模板。从第一天起我们就使用过模板，但直到现在才有必要定义一个。标准库提供了迄今为止我们所需的一切，但我们不能迷信魔法，因此需要考察标准库的设计者和实现者是如何提供 vector 类型和 string 函数（§21.1，§B.5.4）等设施的。这不仅仅是理论兴趣，因为——和往常一样——标准库中使用的工具和技术对我们自己的代码也最为有用。例如，在第 21 章和第 22 章中，我们展示了如何使用模板实现标准库容器和算法。在第 24 章中，我们展示了如何为科学计算设计矩阵。

基本上，*模板* 是一种机制，允许程序员将类型用作类或函数的参数。编译器随后在我们提供特定类型作为参数时生成特定的类或函数。

### 19.3.1 作为模板参数的类型

我们希望将元素类型作为 *向量* 的参数。因此，我们拿我们的 *向量*，将 *double* 替换为 *T*，其中 *T* 是一个可以赋予“值”的参数，例如 *double*、*int*、*string*、*vector<Record>* 和 *Window*。引入类型参数 *T* 的 C++ 表示法是 *template<typename T>* 前缀，意为“对于所有类型 *T*”。例如：

```
// an almost real vector of Ts:
template<typename T>
class vector {        // read "for all types T" (just like in math!)
    int sz;           // the size
    T* elem;          // a pointer to the elements
    int space;        // size + free space
public:
    vector() : sz(0), elem(nullptr), space(0) { }
    explicit vector(int s) : sz(s), elem(new T[s]), space(s)
    {                       // elements are initialized
        for (int i=0; i<sz; ++i) elem[i]=0;
    }
    vector(const vector&);    // copy constructor
    vector& operator=(const vector&);  // copy assignment
    vector(vector&&);         // move constructor
    vector& operator=(vector&&);  // move assignment
    ~vector() { delete[] elem; }    // destructor
    T& operator[](int n) { return elem[n]; }  // access: return reference
    const T& operator[](int n) const { return elem[n]; }
    int size() const { return sz; }     // the current size
    int capacity() const { return space; }
    void resize(int newsize);           // growth
    void push_back(const T& d);
    void reserve(int newalloc);
};
```

这只是我们 §19.2.6 中的 double 向量，将 double 替换为模板参数 T。我们可以这样使用此类模板 vector：

```
vector<double> vd;          // T is double
vector<int> vi;             // T is int
vector<double*> vpd;        // T is double*
vector<vector<int>> vvi;    // T is vector<T>, in which T is int
```

思考编译器在使用模板时所做工作的一种方式是：它用实际类型（模板实参）替换模板参数来生成类。例如，当编译器在代码中看到 vector<char> 时，它会（在某处）生成类似这样的内容：

```
class vector_char {
    int sz;                 // the size
    char* elem;             // a pointer to the elements
    int space;              // size + free space
public:
    vector_char() : sz(0), elem(nullptr), space(0) { }
    explicit vector_char(int s) : sz(s), elem(new char[s]), space(s)
    {                       // elements are initialized
        for (int i=0; i<sz; ++i) elem[i]=0;
    }
    vector_char(const vector_char&);          // copy constructor
    vector_char& operator=(const vector_char&); // copy-assignment
    vector_char(vector_char&&);               // move constructor
    vector_char& operator=(vector_char&&);    // move-assignment
    ~vector_char();                             // destructor
    char& operator[](int n) { return elem[n]; }   // access: return reference
    const char& operator[](int n) const { return elem[n]; }
    int size() const;                             // the current size
    int capacity() const;
    void resize(int newsize);                     // growth
    void push_back(const char& d);
    void reserve(int newalloc);
};
```
