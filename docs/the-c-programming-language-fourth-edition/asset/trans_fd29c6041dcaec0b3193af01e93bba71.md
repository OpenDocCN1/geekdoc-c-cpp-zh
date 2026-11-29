
// 假设 p1 .. p4 是某处定义的 Points

抽象类提供了一种接口，而不暴露实现细节。例如，操作系统可能会将设备驱动的细节隐藏在抽象类之后：

```cpp
class Character_device {
public:
    virtual int open(int opt) = 0;
    virtual int close(int opt) = 0;
    virtual int read(char* p, int n) = 0;
    virtual int write(const char* p, int n) = 0;
    virtual int ioctl(int ...) = 0; // device I/O control
    virtual ~Character_device() {}
    // virtual destructor
};
```

然后，我们可以将驱动程序指定为派生自 Character_device 的类，并通过该接口操作各种驱动程序。

抽象类所支持的设计风格称为接口继承，与具有状态和/或已定义成员函数的基类所支持的实现继承相对。

这两种方法的组合是可能的。也就是说，我们可以定义和使用同时具有状态和纯虚函数的基类。然而，这种方法的混合可能会令人困惑，并需要格外小心。

随着抽象类的引入，我们拥有了以模块化的方式使用类作为构建块来编写完整程序的基本设施。

## 20.5 访问控制

类的成员可以是 private、protected 或 public：

-   如果是 private，其名称只能由声明它的类的成员函数和友元使用。
-   如果是 protected，其名称只能由声明它的类的成员函数和友元，以及派生自该类的类的成员函数和友元使用（参见 §19.4）。
-   如果是 public，其名称可以由任何函数使用。

这反映了这样一种观点：访问类的函数有三类：实现该类的函数（它的友元和成员）、实现派生类的函数（派生类的友元和成员），以及其他函数。这可以用图形表示：

```
general users
derived class's member functions and friends
own member functions and friends
public:
protected:
private:
```

访问控制统一应用于名称。名称所指向的内容不影响对其使用的控制。这意味着我们可以拥有**私有（private）**成员函数、类型、常量等，以及**私有（private）**数据成员。例如，一个高效的非侵入式列表类通常需要数据结构来跟踪元素。如果列表不需要修改其元素（例如，不要求元素类型具有链接字段），那么它就是*非侵入式*的。用于组织列表的信息和数据结构可以保持为私有：

```cpp
template<class T>
class List {
public:
    void insert(T);
    T get();
    // ...
private:
    struct Link { T val; Link* next; };
    struct Chunk {
        enum { chunk_size = 15 };
        Link v[chunk_size];
        Chunk* next;
    };
    Chunk* allocated;
    Link* free;
    Link* get_free();
    Link* head;
};
```

公共函数的定义相当简单直接：

```cpp
template<class T>
void List<T>::insert(T val)
{
    Link* lnk = get_free();
    lnk->val = val;
    lnk->next = head;
    head = lnk;
}
```

```cpp
template<class T>
T List<T>::get()
{
    if (head == 0)
        throw Underflow{}; // Underflow is my exception class
    Link* p = head;
    head = p->next;
    p->next = free;
    free = p;
    return p->val;
}
```

通常，支撑函数（这里是私有函数）的定义要更棘手一些：

```cpp
template<class T>
typename List<T>::Link* List<T>::get_free()
{
    if (free == 0) {
        // ... allocate a new chunk and place its Links on the free list ...
    }
    Link* p = free;
    free = free->next;
    return p;
}
```

在成员函数定义中，通过写 List<T>:: 可以进入 List<T> 的作用域。然而，由于 get_free() 的返回类型在名称 List<T>::get_free() 之前被提到，因此必须使用完整名称 List<T>::Link，而不能使用缩写 Link。另一种方法是使用返回类型的后缀表示法（§12.1.4）：

```cpp
template<class T>
auto List<T>::get_free() -> Link*
{
    // ...
}
```

非成员函数（友元除外）不具有这样的访问权限：

```cpp
template<typename T>
void would_be_meddler(List<T>* p)
{
    List<T>::Link* q = 0;
    // error: List<T>::Link is private
    // ...
    q = p->free; // error: List<T>::free is private
    // ...
    if (List<T>::Chunk::chunk_size > 31) {
        // error: List<T>::Chunk::chunk_size is private
        // ...
    }
}
```

在 class 中，成员默认是 private；在 struct 中，成员默认是 public（§16.2.4）。

使用成员类型的明显替代方案是将类型放在外围命名空间中。例如：

```cpp
template<class T>
struct Link2 {
    T val;
    Link2* next;
};
```

```cpp
template<class T>
class List {
private:
    Link2<T>* free;
    // ...
};
```

Link 隐式地由 List<T> 的参数 T 参数化。对于 Link2，我们必须显式地指定这一点。

如果成员类型不依赖于模板类的所有参数，非成员版本可能更可取；参见 §23.4.6.3。

如果嵌套类本身通常没有用，并且外围类需要访问其表示，那么将成员类声明为**友元（friend）**（§19.4.2）可能是个好主意：`template<class T> class List;`

```cpp
template<class T>
class Link3 {
    friend class List<T>;
    // only List<T> can access Link<T>
    T val;
    Link3* next;
};
```

```cpp
template<class T>
class List {
private:
    Link3<T>* free;
    // ...
};
```

编译器可能会重新排序具有单独访问说明符的类的各个部分（§8.2.6）。例如：

```cpp
class S {
public:
    int m1;
public:
    int m2;
};
```

编译器可能会决定在 S 对象的布局中让 m2 排在 m1 前面。这样的重新排序可能会让程序员感到意外，并且依赖于实现，因此没有充分理由不要为数据成员使用多个访问说明符。

### 20.5.1 protected 成员

在设计类层次结构时，我们有时会提供一些函数，它们旨在供派生类的实现者使用，而不供一般用户使用。例如，我们可以为派生类实现者提供一个（高效的）未检查访问函数，并为其他人提供（安全的）已检查访问。

将未检查版本声明为 protected 即可实现这一点。例如：

```cpp
class Buffer {
public:
    char& operator[](int i);
    // checked access
    // ...
protected:
    char& access(int i);
    // unchecked access
    // ...
};
```

```cpp
class Circular_buffer : public Buffer {
public:
    void reallocate(char* p, int s);
    // change location and size
    // ...
};
```

```cpp
void Circular_buffer::reallocate(char* p, int s) // change location and size
{
    // ...
    for (int i=0; i!=old_sz; ++i)
        p[i] = access(i);
    // no redundant checking
    // ...
}
```

```cpp
void f(Buffer& b)
{
    b[3] = 'b';
    // OK (checked)
    b.access(3) = 'c';
    // error: Buffer::access() is protected
}
```

另一个例子参见 §21.3.5.2 中的 Window_with_border。

派生类只能针对自身类型的对象访问基类的 protected 成员：

```cpp
class Buffer {
protected:
    char a[128];
    // ...
};
```

```cpp
class Linked_buffer : public Buffer {
    // ...
};
```

```cpp
class Circular_buffer : public Buffer {
    // ...
    void f(Linked_buffer* p)
    {
        a[0] = 0;
        // OK: access to Circular_buffer's own protected member
        p->a[0] = 0;
        // error: access to protected member of different type
    }
};
```

这可以防止当一个派生类破坏属于其他派生类的数据时本会发生的细微错误。

### 20.5.1.1 protected 成员的使用

简单的 private/public 数据隐藏模型很好地服务于具体类型（§16.3）的概念。

然而，当使用派生类时，一个类有两类用户：派生类和“一般公众”。实现该类操作的成员和友元代表这些用户操作类对象。private/public 模型允许程序员清晰地区分实现者和一般公众，但它没有提供专门迎合派生类的方式。

被声明为 protected 的成员比被声明为 private 的成员更容易被滥用。特别地，将数据成员声明为 protected 通常是一个设计错误。将大量数据放在一个公共类中供所有派生类使用，会使这些数据面临被破坏的风险。更糟的是，protected
