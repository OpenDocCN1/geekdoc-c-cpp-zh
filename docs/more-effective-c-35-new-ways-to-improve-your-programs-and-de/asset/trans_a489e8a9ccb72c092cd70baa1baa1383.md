

派生类中以及一个指向非 const T 的原生指针。然而，这样做会很浪费，因为 `SmartPtr` 对象将包含两个原生指针：一个是从 `SmartPtrToConst` 继承的，另一个是 `SmartPtr` 本身中的。

这个问题通过采用 C 语言世界的老掉牙法宝——联合体（union）来解决，联合体在 C++ 中和在 C 中一样有用。该联合体受保护，因此两个类都可以访问它，并且它包含两种必要的原生指针类型。`SmartPtrToConst<T>` 对象使用 `constPointee` 指针，`SmartPtr<T>` 对象使用 `pointee` 指针。因此，我们无需为多个指针分配空间，就能获得两种不同指针的优势。这就是联合体的妙处。当然，两个类的成员函数必须自行限制只使用适当的指针，编译器不会在强制执行该约束方面提供任何帮助。这就是联合体的风险。

有了这种新设计，我们就得到了想要的行为：

```
SmartPtr<CD> pCD = new CD("Famous Movie Themes");
SmartPtrToConst<CD> pConstCD = pCD; // fine
```

### 评估

这就结束了智能指针的话题，但在离开这个话题之前，我们应该问一个问题：它们值得费这个劲吗，尤其是当你的编译器不支持成员函数模板时？

通常是值得的。例如，Item 29 中的引用计数代码通过使用智能指针得到了极大的简化。此外，正如该示例所示，某些智能指针的用途范围足够有限，以至于诸如空性测试、转换为原生指针、基于继承的转换以及对指向 const 的指针的支持等都无关紧要。与此同时，智能指针的实现、理解和维护都可能很棘手。使用智能指针调试代码比使用原生指针调试代码更困难。无论你多么努力，都永远无法设计出一个能够无缝替代其原生指针对应物的通用智能指针。

尽管如此，智能指针仍然使得在代码中实现某些原本难以实现的效果成为可能。智能指针应谨慎使用，但每个 C++ 程序员迟早都会发现它们很有用。

## Item 29: Reference counting.

引用计数是一种允许多个具有相同值的对象共享该值的单一表示的技术。使用该技术有两种常见的动机。第一种是简化堆对象周围的簿记工作。一旦通过调用 `new` 分配了对象，跟踪谁 `**拥有**` 该对象就至关重要，因为所有者——且只有所有者——负责对其调用 `delete`。但是，随着程序的运行（例如通过作为参数传递指针），所有权可以在对象之间转移，因此跟踪对象的所有权是一项艰苦的工作。像 `auto_ptr`（参见 Item 9）这样的类可以帮助完成这项任务，但经验表明，大多数程序仍然无法做到这一点。引用计数消除了跟踪对象所有权的负担，因为当对象采用引用计数时，它拥有自己。当不再有人使用它时，它会自动销毁。因此，引用计数构成了一种简单的垃圾回收形式。

使用引用计数的第二种动机是简单的常识。如果许多对象具有相同的值，那么多次存储该值是愚蠢的。相反，最好让所有具有该值的对象共享其表示。这样做不仅节省内存，还能使程序运行得更快，因为不需要构建和销毁相同值的冗余副本。

像大多数简单的想法一样，这个想法悬浮在一个有趣细节的海洋之上。上帝是否在细节中未可知，但引用计数的成功实现肯定在细节中。然而，在深入细节之前，让我们先掌握基础。一个好的开始方式是看看我们最初是如何拥有许多具有相同值的对象的。以下是一种方法：

```
class String {
public:
	// the standard string type may
	// employ the techniques in this
	// Item, but that is not required
	String(const char *value = "");
	String& operator=(const String& rhs);
	...
private:
	char *data;
};
String a, b, c, d, e;
a = b = c = d = e = "Hello";
```

显而易见，对象 a 到 e 都具有相同的值，即 "Hello"。该值的表示方式取决于 String 类的实现方式，但常见的实现会让每个 String 对象携带其自身的值副本。例如，String 的赋值运算符可能像这样实现：

```
String& String::operator=(const String& rhs)
{
    if (this == &rhs) return *this;

    delete [] data;
    data = new char[strlen(rhs.data) + 1];
    strcpy(data, rhs.data);

    return *this;
}
```

鉴于此实现，我们可以如下设想五个对象及其值：

![](img/cf6caacae3d358edd9446ba5c4af14fa_200_0.png)

这种方法中的冗余显而易见。在理想世界中，我们希望将图片更改为如下所示：

![](img/cf6caacae3d358edd9446ba5c4af14fa_200_1.png)

这里只存储了一份值 “Hello” 的副本，所有具有该值的 String 对象都共享其表示。

在实践中，无法实现这个理想，因为我们需要跟踪有多少个对象正在共享一个值。如果上面的对象 a 被赋予了不同于 “Hello” 的值，我们就不能销毁值 “Hello”，因为还有四个其他对象需要它。另一方面，如果只有一个对象具有值 “Hello” 并且该对象超出了作用域，那么没有对象具有该值，我们必须销毁该值以避免资源泄漏。

需要存储当前正在共享——引用——一个值的对象数量的信息，这意味着我们的理想图片必须稍作修改，以考虑引用计数的存在：

![](img/cf6caacae3d358edd9446ba5c4af14fa_201_0.png)

（有些人把这个数字称为使用计数，但我不是其中之一。C++ 已经有足够多的自身特性了；它最后需要的就是术语派系主义。）

### 实现引用计数

创建一个引用计数的 String 类并不困难，但确实需要注意细节，因此我们将逐步讲解此类类中最常见成员函数的实现。然而，在这样做之前，重要的是要认识到，我们需要一个地方来存储每个 String 值的引用计数。该地方不能在 String 对象中，因为我们需要每个字符串值一个引用，而不是每个字符串对象一个引用计数。这意味着值和引用计数之间存在耦合，因此我们将创建一个类来存储引用计数及其跟踪的值。我们将此类称为 StringValue，并且因为它存在的唯一理由是帮助实现 String 类，我们将其嵌套在 String 的私有部分中。此外，将 String 的所有成员函数完全访问 StringValue 数据结构会很方便，因此我们将 StringValue 声明为一个 struct。这是一个值得知道的技巧：在类的私有部分中嵌套一个 struct，是向类的所有成员提供对 struct 的访问权限，但拒绝其他所有人访问（当然，类的友元除外）的便捷方式。

我们的基本设计如下：

```
class String {
public:
... // the usual String member
// functions go here
private:
struct StringValue { ... }; // holds a reference count
// and a string value
StringValue *value; // value of this String
};
```

我们可以给这个类起一个不同的名字（也许是 RCString）来强调它是使用引用计数实现的，但类的实现不应该是该类客户关心的问题。相反，客户应该只关心类的公共接口。我们对 String 接口的引用计数实现支持与非引用计数版本完全相同的操作，那么为什么要通过将实现决策嵌入到与抽象概念对应的类名中来搞混概念水域呢？为什么要这样做呢？所以我们不这么做。

### 以下是 StringValue：

```
class String {
private:
  struct StringValue {
    size_t refCount;
    char *data;
    StringValue(const char *initValue);
    ~StringValue();
  };
  ...
}
String::StringValue::StringValue(const char *initValue)
: refCount(1)
{
  data = new char[strlen(initValue) + 1];
  strcpy(data, initValue);
}
String::StringValue::~StringValue()
{
  delete [] data;
}
```

仅此而已，而且很明显，这远远不足以实现引用计数字符串的完整功能。首先，既没有拷贝构造函数，也没有赋值

