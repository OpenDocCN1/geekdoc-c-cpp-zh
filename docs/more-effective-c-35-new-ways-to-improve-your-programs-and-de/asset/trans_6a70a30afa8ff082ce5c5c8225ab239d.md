

运算符，另一方面，没有对 `refCount` 字段进行操作。别担心——缺失的功能将由 `String` 类提供。`StringValue` 的主要目的是给我们一个地方，将特定值与共享该值的 `String` 对象数量关联起来。`StringValue` 就能做到这一点，这就足够了。

现在我们准备好逐一了解 `String` 的成员函数了。我们将从构造函数开始：

```
class String {
public:
    String(const char *initValue = "");
    String(const String& rhs);
    ...
};
```

第一个构造函数的实现尽可能简单。我们使用传入的 `char*` 字符串创建一个新的 `StringValue` 对象，然后让正在构造的 `String` 对象指向这个新创建的 `StringValue`：

```
String::String(const char *initValue)
: value(new StringValue(initValue))
{}
```

对于如下形式的客户端代码，

```
String s("More Effective C++");
```

最终得到的数据结构如下：

![](img/cf6caacae3d358edd9446ba5c4af14fa_203_0.png)

分别构造但初始值相同的 `String` 对象不共享数据结构，因此如下形式的客户端代码，

```
String s1("More Effective C++");
String s2("More Effective C++");
```

会得到这个数据结构：

![](img/cf6caacae3d358edd9446ba5c4af14fa_203_1.png)

可以通过让 `String`（或 `StringValue`）跟踪现有的 `StringValue` 对象，仅针对真正唯一的字符串创建新对象来消除这种重复，但对引用计数的此类改进有些偏离正轨。因此，我将把它们留给读者作为那令人畏惧和厌恶的练习。

`String` 的拷贝构造函数不仅不受束缚，而且高效：新创建的 `String` 对象与正在被复制的 `String` 对象共享同一个 `StringValue` 对象：

```
String::String(const String& rhs)
: value(rhs.value)
{
    ++value->refCount;
}
```

从图形上看，如下代码，

```
String s1("More Effective C++");
String s2 = s1;
```

会产生这个数据结构：

![](img/cf6caacae3d358edd9446ba5c4af14fa_204_0.png)

这比传统的（非引用计数的）`String` 类高效得多，因为不需要为字符串值的第二个副本分配内存，以后也不需要释放该内存，更不需要复制本应存入该内存的值。相反，我们只需复制一个指针并递增引用计数。

`String` 析构函数也很容易实现，因为大多数时候它什么都不做。只要 `StringValue` 的引用计数不为零，就至少有一个 `String` 对象在使用该值；因此它不能被销毁。只有当被销毁的 `String` 是该值的唯一用户——即该值的引用计数为 1 时——`String` 析构函数才应销毁 `StringValue` 对象：

```
class String {
public:
    ~String();   // ...
};
...

String::~String()
{
    if (--value->refCount == 0) delete value;
}
```

将此函数的效率与非引用计数实现的析构函数进行比较。这样的函数总会调用 `delete`，并且几乎肯定会有非平凡的运行时开销。只要不同的 `String` 对象有时确实具有相同的值，上述实现有时只需递减一个计数器并将其与零比较即可。

如果到这时引用计数的优势仍不明显，那你只是没在认真听讲。

`String` 的构造和销毁就这些，所以我们将继续讨论 `String` 赋值运算符：

```
class String {
public:
    String& operator=(const String& rhs);
    ...
};
```

当客户端编写如下代码时，

```
s1 = s2; // s1 and s2 are both String objects
```

赋值的结果应该是 `s1` 和 `s2` 都指向同一个 `StringValue` 对象。因此在赋值期间应递增该对象的引用计数。此外，赋值前 `s1` 指向的 `StringValue` 对象的引用计数应递减，因为 `s1` 不再拥有该值。如果 `s1` 是唯一拥有该值的 `String`，则应销毁该值。在 C++ 中，这一切如下所示：

```
String& String::operator=(const String& rhs)
{
    if (value == rhs.value) { // do nothing if the values
        return *this; // are already the same; this
    } // subsumes the usual test of
    // this against rhs

    if (--value->refCount == 0) { // destroy this's value if
        delete value; // no one else is using it
    }

    value = rhs.value; // have *this share rhs's
    ++value->refCount; // value

    return *this; // value
}
```

## 写时复制

为了完善对引用计数字符串的考察，请考虑数组下标运算符（`[]`），它允许读写字符串中的单个字符：

```
class String {
public:
  const char& operator[](int index) const; // for const Strings
  char& operator[](int index); // for non-const Strings
  ...
};
```

此函数 const 版本的实现很简单，因为它是只读操作；字符串的值不会受到影响：

```
const char& String::operator[](int index) const
{
  return value->data[index];
}
```

（此函数遵循 C++ 的伟大传统，对 `index` 不进行任何合理性检查。和往常一样，如果你希望更严格的参数验证，很容易添加。）

`operator[]` 的非 const 版本则完全是另一回事。此函数可能被调用来读取一个字符，但也可能被调用来写入一个字符：

```
String s;
...
cout << s[3]; // this is a read
s[5] = 'x'; // this is a write
```

我们希望以不同的方式处理写入。简单的读取可以像上面 `operator[]` 的 const 版本一样处理，但写入必须以完全不同的方式实现。

当我们修改 `String` 的值时，必须小心避免修改碰巧共享同一 `StringValue` 对象的其他 `String` 对象的值。不幸的是，C++ 编译器无法告诉我们特定的 `operator[]` 用法是用于读取还是写入，因此我们必须悲观地假设所有对非 const `operator[]` 的调用都是用于写入。（代理类可以帮助我们区分读取和写入——参见第 30 条。）

为了安全地实现非 const `operator[]`，我们必须确保没有其他 `String` 对象共享即将被假定写入修改的 `StringValue`。简而言之，每当我们返回指向该 `StringValue` 对象内部字符的引用时，必须确保该 `String` 的 `StringValue` 对象的引用计数恰好为一。具体做法如下：

```
char& String::operator[](int index)
{
    // if we're sharing a value with other String objects,
    // break off a separate copy of the value for ourselves
    if (value->refCount > 1) {
        --value->refCount; // decrement current value's
        // refCount, because we won't
        // be using that value any more
        value =
        new StringValue(value->data); // make a copy of the
        // value for ourselves
    }
    // return a reference to a character inside our
    // unshared StringValue object
    return value->data[index];
}
```

这一想法——在不得不在自己的值副本上进行写入之前，先与其他对象共享该值——在计算机科学中有着悠久而卓越的历史，尤其是在操作系统中，进程通常被允许共享页面，直到它们想要修改自己页面副本上的数据。这种技术足够常见，以至于有了一个名字：写时复制。它是更一般效率方法的一个具体示例，即惰性求值（参见第 17 条）。

## 指针、引用和写时复制

这种写时复制实现使我们几乎可以同时保持效率和正确性。还有一个持续存在的问题。请考虑这段代码：

```
String s1 = "Hello";
char *p = &s1[1];
```

此时我们的数据结构如下：

![](img/cf6caacae3d358edd9446ba5c4af14fa_207_0.png)

现在请考虑一条额外的语句：

```
String s2 = s1;
```

