
重载 -> 的主要用途是创建“智能指针”，即表现得像指针的对象，此外，每当通过它们访问对象时还会执行某些操作。标准库的“智能指针” unique_ptr 和 shared_ptr（§5.2.1）提供了 operator ->。

作为示例，我们可以定义一个类 Disk_ptr 来访问存储在磁盘上的对象。Disk_ptr 的构造函数接受一个可用于在磁盘上找到该对象的名字。当通过 Disk_ptr 访问时，Disk_ptr::operator->() 会把对象调入主存，而 Disk_ptr 的析构函数最终会把更新后的对象写回磁盘：

```cpp
template<typename T>
class Disk_ptr {
    string identifier;
    T* in_core_address;
    // ...
public:
    Disk_ptr(const string& s) : identifier(s), in_core_address(nullptr) {}
    ~Disk_ptr() { write_to_disk(in_core_address, identifier); }
    T* operator->() {
        if (in_core_address == nullptr)
            in_core_address = read_from_disk(identifier);
        return in_core_address;
    }
};
```

Disk_ptr 可以这样使用：

```cpp
struct Rec {
    string name;
    // ...
};

void update(const string& s) {
    Disk_ptr<Rec> p {s}; // Get Disk_ptr for s
    p->name = "Roscoe"; // Update s; if necessary, first retrieve from disk
    // ...
    // p's destructor writes back to disk
}
```

当然，一个实际的程序会包含错误处理代码，并采用不那么幼稚的方式与磁盘交互。

对于普通指针，使用 -> 等同于一元 * 和 [] 的某些用法。给定一个类 Y，其 ->、* 和 [] 具有默认含义，并有一个名为 p 的 Y*，那么：

```cpp
p->m == (*p).m // is true
(*p).m == p[0].m // is true
p->m == p[0].m // is true
```

通常，对于用户定义的运算符并不提供这样的保证。可以在需要的地方提供这种等价性：

```cpp
template<typename T>
class Ptr {
    T* p;
public:
    T* operator->() { return p; }
    T& operator*() { return *p; }
    T& operator[](int i) { return p[i]; }
};
```

如果你提供了这些运算符中的不止一个，那么提供这种等价性可能是明智的，正如为某个类 X 的简单变量 x 提供了 +、++、= 和 += 时，确保 x++ 和 x+=1 与 x=x+1 具有相同的效果是明智的一样。

-> 的重载对一类有趣的程序很重要，而不仅仅是一个小小的奇趣。原因在于间接引用是一个关键概念，而重载 -> 提供了一种干净、直接且高效的方式在程序中表示间接引用。迭代器（第 33 章）为此提供了一个重要的例子。

运算符 -> 必须是非静态成员函数。如果使用它，其返回类型必须是指针，或者是一个可以对其应用 -> 的类的对象。模板类成员函数的函数体只在该函数被使用时才会被检查（§26.2.1），因此我们可以定义 operator->() 而无需担心像 Ptr<int> 这样对 -> 没有意义的类型。

尽管 -> 和 .（点）相似，但没有办法重载 operator .（点）。

## 19.2.4 递增与递减

一旦人们发明了“智能指针”，他们往往会决定提供递增运算符 ++ 和递减运算符 --，以对应这些运算符在内置类型上的用法。当目标是用一种“智能指针”类型替换普通指针类型，而该类型具有相同的语义，只是增加了一些运行时错误检查时，这一点尤其明显和必要。例如，考虑下面这个麻烦的传统程序：

```cpp
void f(X a)
{
    X* p = &v[0];
    p--;
    *p = a; // oops: p out of range, uncaught
    ++p;
    *p = a; // OK
}
```

在这里，我们可能想把 X* 替换为类 Ptr<X> 的对象，只有当它确实指向一个 X 时才能被解引用。我们还希望确保只有当 p 指向数组内的一个对象、并且递增和递减操作产生该数组内的一个对象时，p 才能被递增和递减。也就是说，我们想要类似这样的东西：

```cpp
void f2(Ptr<X> a)        // checked
{
    X v[200];
    Ptr<X> p(&v[0], v);
    p--;
    *p = a;    // run-time error: p out of range
    ++p;
    *p = a;    // OK
}
```

递增和递减运算符在 C++ 运算符中是独一无二的，因为它们既可以作为前缀运算符也可以作为后缀运算符使用。因此，我们必须为 Ptr<T> 定义前缀和后缀的递增与递减。例如：

```cpp
template<typename T>
class Ptr {
    T* ptr;
    T* array;
    int sz;
public:
    template<int N>
        Ptr(T* p, T(&a)[N]);        // bind to array a, sz==N, initial value p
    Ptr(T* p, T* a, int s);         // bind to array of size s, initial value p
    Ptr(T* p);                      // bind to single object, sz==0, initial value p

    Ptr& operator++();              // prefix
    Ptr operator++(int);            // postfix

    Ptr& operator--();              // prefix
    Ptr operator--(int);            // postfix

    T& operator*();                 // prefix
};
```

int 参数用于表明该函数是为 ++ 的后缀应用而调用的。这个 int 从不被使用；该参数只是一个用于区分前缀应用和后缀应用的哑元。记住 operator++ 的哪个版本是前缀的办法是：不带哑元参数的版本是前缀，就像所有其他一元算术和逻辑运算符一样。哑元参数只用于“古怪的”后缀 ++ 和 --。

在设计时可以考虑省略后缀 ++ 和 --。它们不仅在语法上古怪，而且往往比前缀版本略微更难实现、效率更低、使用频率更低。例如：

```cpp
template<typename T>
Ptr& Ptr<T>::operator++()
{
    // ... check that ptr+1 can be pointed to ...
    return ++ptr;
}
```

```cpp
template<typename T>
Ptr Ptr<T>::operator++(int)        // increment and return a Ptr with the old value
{
    // ... check that ptr+1 can be pointed to ...
    Ptr<T> old(ptr, array, sz);
    ++ptr;
    return old;
}
```

前置递增运算符可以返回对其对象的引用。后置递增运算符则必须创建一个新对象来返回。

使用 *Ptr*，该示例等价于：

```cpp
void f3(T a)                 // checked
{
    T v[200];
    Ptr<T> p(&v[0], v, 200);
    p.operator--(0);          // suffix: p--
    p.operator*() = a;        // run-time error: p out of range
    p.operator++();           // prefix: ++p
    p.operator*() = a;        // OK
}
```

补全类 *Ptr* 留作练习。一个关于继承行为正确的指针模板在 §27.2.2 中给出。

## 19.2.5 分配与释放

运算符 *new*（§11.2.3）通过调用一个 *operator new()* 来获取其内存。类似地，运算符 *delete* 通过调用一个 *operator delete()* 来释放其内存。用户可以重新定义全局的 *operator new()* 和 *operator delete()*，或者为某个特定的类定义 *operator new()* 和 *operator delete()*。

使用标准库的类型别名 *size_t*（§6.2.8）表示大小，全局版本的声明看起来像这样：

```cpp
void* operator new(size_t);              // use for individual object
void* operator new[](size_t);            // use for array
void  operator delete(void*, size_t);    // use for individual object
void  operator delete[](void*, size_t);  // use for array
```

```cpp
// for more versions, see §11.2.4
```

也就是说，当 *new* 需要为类型为 *X* 的对象在自由存储区（free store）中获取内存时，它会调用 *operator new(sizeof(X))*。类似地，当 *new* 需要为 *N* 个类型为 *X* 的对象组成的数组在自由存储区中获取内存时，它会调用 *operator new[](N*sizeof(X))*。一个 *new* 表达式请求的内存可能多于 *N* * sizeof(*X*) 所指示的量，但它总是以字符数（即字节数）为单位来这样做。替换全局的 *operator new()* 和 *operator delete()* 不是胆小者能做的事，也不推荐这样做。毕竟，别人可能依赖默认行为的某些方面，甚至可能已经提供了这些函数的其他版本。
