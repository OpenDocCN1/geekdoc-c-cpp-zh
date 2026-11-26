

对 `operator new[](std::size_t)` 或 `operator new[](std::size_t, const std::nothrow_t&)` 的调用。

`operator new[]()` 的常见实现策略是在函数返回的实际指针之前的内存中存储数组的大小。该实现中对应的 `operator delete[]()` 函数会知晓此约定。但是，如果将 `operator new[]()` 返回的指针传递给 `operator delete()`，内存释放函数可能会误解要释放的存储大小，导致堆内存损坏。

如果在单个对象上调用 `delete[]()` 函数，也会出现类似问题。在 `operator new[]()` 将数组大小存储在函数返回的实际指针之前的内存中的实现上，`operator delete[]()` 假设该值表示数组的大小。如果传递给 `operator delete[]()` 函数的指针不是由 `operator new[]()` 分配的，则该值不太可能是正确的。此错误经常会导致崩溃，因为对象的析函数会根据此位置存储的值被调用任意次数 [Dowd 2007]。

可以通过直接调用 `operator new()` 分配原始内存，但不会调用构造函数。重要的是不要在原始内存上调用析函数：

![](img/306ff08bf9633cc820247ee762b7c9da_115_0.png)

```
1 string *sp = static_cast<string *>
2 (operator new(sizeof(string));
3 ...
4 delete sp; // error!
5 operator delete (sp); // correct!
6
```

## 成员 new

函数 `operator new()`、`operator new[]()`、`operator delete()` 和 `operator delete[]()` 可以定义为成员函数。它们是静态成员函数，会隐藏同名的继承函数或命名空间作用域函数。与其他内存管理函数一样，保持它们正确配对很重要。示例 4.10 中的代码片段展示了配对不当的成员函数。

### 示例 4.10. 未能正确配对 `operator new()` 和成员 `new()`

![](img/306ff08bf9633cc820247ee762b7c9da_115_1.png)

```
01 class B {
02   public:
03     void *operator new(size_t);
04     // no operator delete!
05     ...
06   };
07   ...
08   B *bp = new B; // uses member new
09   delete bp; // uses global delete!
10
```

## 配置 new

如果使用 `operator delete()`，而对象使用的内存不是通过调用 `operator new()` 获得的，则可能会发生内存损坏。此状况可能被利用，因为它可能允许越界内存访问。

示例 4.11 中的代码片段展示了配置 `new` 与 `delete` 的错误配对，随后是正确的用法。

### 示例 4.11. 配置 `new` 的正确和错误用法

![](img/306ff08bf9633cc820247ee762b7c9da_115_2.png)

```
1 void *addr = reinterpret_cast<void *>(0x00FE0000);
2 Register *rp = new (addr) Register;
3 ...
4 delete rp; // error!
5 ...
6 rp->~Register();
7 rp = new (addr) Register;
8 rp->~Register(); // correct
```

内存分配函数和内存释放函数的正确配对列于表 4.1 中。

| 分配器 | 释放器 |
| :--- | :--- |
| aligned_alloc(), calloc(), malloc(), realloc() | free() |
| operator new() | operator delete() |
| operator new[]() | operator delete[]() |
| 成员 new() | 成员 delete() |
| 成员 new[]() | 成员 delete[]() |
| 配置 new() | 析函数 |
| alloca() | 函数返回 |

所有 C++ 代码都应严格遵守这些配对。

CERT C++ 安全编码标准 [SEI 2012b]，“MEM39-CPP. 由内存分配函数分配的资源必须使用相应的内存释放函数释放”，进一步阐述了此问题。

## 多次释放内存

图 4.1 说明了另一种危险情况，即内存可能被多次释放。此图显示了两个共享公共元素的链表数据结构。此类竞争数据结构并不少见，但在释放内存时会引入问题。如果程序遍历每个链表并释放每个内存块指针，则多个内存块将被释放两次。如果程序只遍历一个列表（然后释放两个列表结构），则会发生内存泄漏。在这两种选择中，内存泄漏比释放同一内存两次危险性小。如果内存泄漏不是选项，则必须采用不同的解决方案。

![](img/306ff08bf9633cc820247ee762b7c9da_116_0.png)

### 图 4.1. 共享公共元素的链表数据结构

包含指针的标准 C++ 容器不会删除指针所引用的对象：

单击此处查看代码图像

```cpp
vector<Shape *> pic;
pic.push_back(new Circle);
pic.push_back(new Triangle);
pic.push_back(new Square);

// leaks memory when pic goes out of scope
```

因此，在销毁容器之前有必要删除容器的元素：

单击此处查看代码图像

```cpp
template <class Container>
inline void
release_items(Container& c) {
    typename Container::iterator i;
    for (i = c.begin(); i != c.end(); ++i) {
        delete *i;
    }
}
...
vector<Shape *> pic;
...
```

```
12 releaseItems(pic);
```

不幸的是，此解决方案可能导致双重释放漏洞：

单击此处查看代码图像

```
01 vector<Shape *> pic;
02 pic.push_back(new Circle);
03 pic.push_back(new Triangle);
04 pic.push_back(new Square);
05 ...
06 list<Shape *> picture;
07 picture.push_back(pic[2]);
08 picture.push_back(new Triangle);
09 picture.push_back(pic[0]);
10 ...
11 releaseItems(pic);
12 releaseElems(pic); // oops!
```

该代码也不是异常安全的。如果第二个 `new` 表达式抛出异常，则在展开期间将销毁向量而不释放第一个 `new` 表达式分配的内存。使用引用计数智能指针作为容器元素更安全，而且越来越常见。

单击此处查看代码图像

```
1 typedef std::shared_ptr<Shape> SP;
2
3 vector<SP> pic;
4 pic.push_back(SP(new Circle));
5 pic.push_back(SP(new Triangle));
6 pic.push_back(SP(new Square));
7 // no cleanup necessary...
```

智能指针是重载了 `->` 和 `*` 运算符以表现得像指针的类类型。智能指针通常比原始指针更安全，因为它们可以提供原始指针不具备的增强行为，例如垃圾回收、检查空值以及防止在特定上下文中不适当或危险的原始指针操作（例如指针算术和指针复制）。

引用计数智能指针为其引用的对象维护引用计数。当引用计数降为零时，对象将被销毁。

最常用的引用计数智能指针是 C++ 标准库中定义的 `std::shared_ptr` 类模板。此外，还有许多临时引用计数智能指针可用。

使用智能指针可以避免复杂性：

单击此处查看代码图像

```
01 vector<SP> pic;
02 pic.push_back(SP(new Circle));
03 pic.push_back(SP(new Triangle));
04 pic.push_back(SP(new Square));
05 ...
06 list<SP> picture;
07 picture.push_back(pic[2]);
08 picture.push_back(SP(new Triangle));
09 picture.push_back(pic[0]);
10 ...
11 // no cleanup necessary!
```

图 4.2 说明了 `pic` 向量和 `picture` 列表以及共享引用计数对象池。

![](img/306ff08bf9633cc820247ee762b7c9da_118_0.png)

### 图 4.2. 带有共享引用计数对象池的 pic 向量和 picture 列表

## 释放函数抛出异常

如果释放函数通过抛出异常终止，则行为是未定义的。释放函数（包括全局 `operator delete()` 函数、其数组形式及其用户定义的重载）通常在销毁类类型对象时调用，这包括因异常导致的栈展开。允许在栈展开期间抛出的异常逃逸会导致调用 `std::terminate()`，其默认效果是调用 `std::abort()`。此类情况可能被利用作为拒绝服务攻击的机会。因此，释放函数必须避免抛出异常。此问题由 _CERT C++ 安全编码标准_ [SEI 2012b], "ERR38-CPP. 释放函数不得抛出异常。"进一步描述。

示例 4.12 进一步说明了此问题。用户定义的释放函数 `UserClass::operator delete() {}` 在 `some_condition` 计算结果为 true 时抛出异常。如果在调用数组 new 表达式期间，数组元素之一的构造函数抛出异常，则会展开栈，销毁所有成功构造的数组元素，并调用 `UserClass::operator delete[]()`。在第一个异常仍 _正在进行中_（即尚未被处理）时允许 `UserClass::operator delete[]()` 抛出另一个异常，会导致未定义行为，通常会导致程序异常终止。

### 示例 4.12. 释放函数抛出异常

单击此处查看代码图像

```
01 class UserClass {
02 public:
03 // ...
04 UserClass() /* may throw */
05 static void* operator new[](std::size_t);
06 static void operator delete[] (void *ptr) {
07 if (some_condition)
08 throw std::runtime_error("deallocating a bad pointer");
09 // ...
10 }
11 };
12
13 void f(std::size_t nelems) {
14 UserClass *array = new UserClass[nelems];
15 // ...
16 delete[] array;
17 }
```

## 4.5. 内存管理器

