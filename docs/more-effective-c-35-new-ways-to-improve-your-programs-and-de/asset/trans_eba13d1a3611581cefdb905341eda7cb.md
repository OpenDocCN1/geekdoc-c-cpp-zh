
坦率地说，对引用计数对象的写入可能涉及复制整个数据结构，但读取永远不需要超过简单返回一个值。不幸的是，在 `operator[]` 内部，无法确定函数被调用的上下文；在 `operator[]` 内部无法区分左值用法和右值用法。

“但等等，”你说，“我们不需要这样做。我们可以基于其 const 性重载 `operator[]`，这样就能区分读取和写入了。”换句话说，你建议我们这样解决问题：

```
class String {
public:
    const char& operator[](int index) const; // for reads
    char& operator[](int index); // for writes
    ...
};
```

唉，这行不通。编译器在 const 和非 const 成员函数之间做选择时，仅查看调用函数的 *对象* 是否为 const。不会考虑调用的上下文。因此：

```
String s1, s2;
...
cout << s1[5]; // calls non-const operator[],
             // because s1 isn't const
s2[5] = 'x'; // also calls non-const
             // operator[]: s2 isn't const
s1[3] = s2[8]; // both calls are to non-const
             // operator[], because both s1
             // and s2 are non-const objects
```

因此，重载 `operator[]` 无法区分读取和写入。

在第 29 条中，我们对此不尽如人意的现状无可奈何，并做出了保守假设：所有对 `operator[]` 的调用都是为了写入。这一次，我们不会这么轻易放弃。在 `operator[]` 内部区分左值和右值用法可能是不可能的，但我们仍然想要做到这一点。因此我们会找到一种方法。如果你允许自己受限于可能的事，生活还有什么乐趣？

我们的方法基于这样一个事实：虽然在 `operator[]` 内部可能无法判断 `operator[]` 是在左值还是右值上下文中被调用，但如果我们 *推迟* 左值与右值操作，直到看到 operator[] 的结果如何被使用，我们仍然可以区别对待读取和写入。我们只需要一种方法，在 operator[] 返回后再决定我们的对象是被读取还是被写入。（这是惰性求值的一个示例——参见第 17 条。）

代理类让我们能够争取所需的时间，因为我们可以修改 operator[]，使其返回字符串字符的代理，而不是字符串字符本身。然后我们可以等待，看看代理是如何被使用的。如果它被读取，我们可以事后将对 operator[] 的调用视为读取。如果它被写入，我们必须将对 operator[] 的调用视为写入。

我们稍后会看到这方面的代码，但首先，了解我们将使用的代理很重要。使用代理只有三件事可以做：

- 创建它，即指定它代表哪个字符串字符。
- 将其用作赋值的目标，在这种情况下，你实际上是在对它所代表的字符串字符进行赋值。以这种方式使用时，代理表示对调用了 operator[] 的字符串的左值用法。
- 以任何其他方式使用它。以这种方式使用时，代理表示对调用了 operator[] 的字符串的右值用法。

下面是使用代理类来区分 operator[] 左值和右值用法的引用计数 String 类的类定义：

```
class String { // reference-counted strings;
public: // see Item 29 for details
    class CharProxy { // proxies for string chars
    public:
        CharProxy(String& str, int index); // creation
        CharProxy& operator=(const CharProxy& rhs); // lvalue
        CharProxy& operator=(char c); // uses
        operator char() const; // rvalue
        // use
    private:
        String& theString; // string this proxy pertains to
        int charIndex; // char within that string
        // this proxy stands for
    };
    // continuation of String class
    const CharProxy
    operator[](int index) const; // for const Strings
    CharProxy operator[](int index); // for non-const Strings
    ...
    friend class CharProxy;
private:
    RCPtr<StringValue> value;
};
```

除了添加 CharProxy 类（我们将在下面检查）之外，这个 String 类与第 29 条中的最终 String 类的唯一区别在于，两个 operator[] 函数现在都返回 CharProxy 对象。然而，String 的客户端通常可以忽略这一点，并像往常一样编程，就好像 operator[] 函数返回字符（或对字符的引用——参见第 1 条）：

```
String s1, s2; // reference-counted strings
... // using proxies
cout << s1[5]; // still legal, still works
s2[5] = 'x'; // also legal, also works
s1[3] = s2[8]; // of course it's legal,
// of course it works
```

有趣的是，这并非在于它能工作。有趣的是它如何工作。

首先考虑这条语句：

```
cout << s1[5];
```

表达式 s1[5] 产生一个 CharProxy 对象。针对这种对象未定义输出运算符，因此你的编译器会费力寻找可以应用的隐式类型转换，以使对 operator<< 的调用成功（参见第 5 条）。它们找到了一个：CharProxy 类中声明的从 CharProxy 到 char 的隐式转换。它们会自动调用这个转换运算符，结果是由 CharProxy 表示的字符被打印出来。这代表了所有作为右值使用的 CharProxy 对象所发生的 CharProxy 到 char 的转换。

左值用法的处理方式不同。再看一下

```
s2[5] = 'x';
```

与之前一样，表达式 s2[5] 产生一个 CharProxy 对象，但这次该对象是赋值的目标。调用的是哪个赋值运算符？赋值的目标是一个 CharProxy，因此被调用的赋值运算符位于 CharProxy 类中。这一点至关重要，因为在 CharProxy 赋值运算符内部，我们知道被赋值的 CharProxy 对象正在作为左值使用。因此我们知道，代理所代表的字符串字符正在作为左值使用，我们必须采取必要的措施来实现该字符的左值访问。

同样，语句

```
s1[3] = s2[8];
```

调用两个 CharProxy 对象的赋值运算符，在该运算符内部，我们知道左边的对象正在作为左值使用，右边的对象正在作为右值使用。

“好吧，好吧，好吧，”你抱怨道，“给我看看。”好的。这是 String 的 operator[] 函数的代码：

```
const String::CharProxy String::operator[] (int index) const
{
    return CharProxy(const_cast<String&>(*this), index);
}

String::CharProxy String::operator[] (int index)
{
    return CharProxy(*this, index);
}
```

每个函数只是为请求的字符创建并返回一个代理。对字符本身不采取任何操作：我们推迟此类操作，直到知道访问是用于读取还是写入。

请注意，operator[] 的 const 版本返回一个 const 代理。因为 CharProxy::operator= 不是 const 成员函数，这样的代理不能用作赋值的目标。因此，从 operator[] 的 const 版本返回的代理，以及它所代表的字符，都不能用作左值。幸运的是，这正是我们希望 operator[] 的 const 版本具有的行为。

还要注意，在创建 const operator[] 返回的 CharProxy 对象时，对 *this 使用了 const_cast（参见第 2 条）。这是为了满足 CharProxy 构造函数的约束，该构造函数只接受非 const String。强制转换通常令人担忧，但在这种情况下，operator[] 返回的 CharProxy 对象本身是 const 的，因此没有风险会修改包含代理所引用字符的 String。

operator[] 函数返回的每个代理都会记住它所属的字符串，以及在该字符串中它所代表的字符的索引：

```
String::CharProxy::CharProxy(String& str, int index)
: theString(str), charIndex(index) {}
```

将代理转换为右值很简单——我们只需返回代理所代表字符的副本：

```
String::CharProxy::operator char() const
{
    return theString.value->data[charIndex];
}
```

如果你忘记了 String 对象、其 value 成员以及它指向的 data 成员之间的关系，可以翻到第 29 条来刷新记忆。因为该函数按值返回一个字符，而且 C++ 将这种按值返回的使用限制在右值上下文中，所以这个转换函数只能在合法的右值位置使用。

因此，我们转向 CharProxy 赋值运算符的实现，我们必须在此处理代理所代表的字符正在被用作赋值目标（即左值）的事实。我们可以按如下方式实现 CharProxy 的常规赋值运算符：

```
String::CharProxy&
String::CharProxy::operator=(const CharProxy& rhs)
{
    // if the string is sharing a value with other String objects,
    // break off a separate copy of the value for this string only
    if (theString.value->isShared()) {
        theString.value = new StringValue(theString.value->data);
    }
    // now make the assignment: assign the value of the char
    // represented by rhs to the char
    // represented by *this
    theString.value->data[charIndex] = rhs.theString.value->data[rhs.charIndex];
    return *this;
}
```

如果你将此与第 29 条第 207 页中非 const String::operator[] 的实现进行比较，你会发现它们惊人地相似。这是可以预料的。在第 29 条中，我们悲观地假设所有对非 const operator[] 的调用都是写入，因此我们将其视为写入。在这里，我们将实现写入的代码移到了 CharProxy 的赋值运算符中，这样当非 const operator[] 仅在右值上下文中使用时，我们就可以避免为写入付出代价。顺便说一句，请注意，此函数需要访问 String 的私有数据成员 value。这就是为什么
