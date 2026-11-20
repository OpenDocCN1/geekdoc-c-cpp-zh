
常量表达式——在 C++ 中，常量求值表达式对于以下声明是必要的：

- 数组的边界
- switch 语句中的 case 标签
- 位字段长度的规范
- 枚举的初始化器

在常量表达式中，只允许使用以下操作数：

- 字面量
- 枚举常量
- 常量表达式用于初始化指定为 const 的值
- sizeof 表达式

## 折叠表达式

C++11 支持可变参数模板。这些是具有无限数量模板参数的模板。参数包存储任意数量的参数。此外，使用 C++17，我们可以直接使用二元运算符来减少参数包。因此，你可以使用 C++ 实现 Haskell 的 foldl、foldr、foldl1 和 foldr1 函数。让我们看看如何将列表转换为值。

### 示例

```cpp
#include <iostream>

bool allVar() {
    return true;
}

template<typename C, typename ...Cs>
bool allVar(C c, Cs ... cs){
    return c & allVar(cs...);
}

template<typename... Args>
bool all(Args... args) { return (... && args); }

int main() {
    std::cout << std::boolalpha;
    std::cout << "allVar(): " << allVar()
              << std::endl;
    std::cout << "all(): " << all() <<
              std::endl;
    std::cout << "allVar(true): " <<
              allVar(true) << std::endl;
    std::cout << "all(true): " <<
              all(true) << std::endl;
    std::cout << "allVar(true, true, true, false): " << allVar(true, true, true, false) << std::endl;
    std::cout << "all(true, true, true, false): " << all(true, true, true, false) << std::endl;
}
```

### 输出

```
allVar(true): true
all(true): true
allVar(true, true, false): false
all(true, true, true, false): false
```

### 有两种选项

现在让我们看看产生四种不同折叠表达式的两种折叠表达式变体。折叠表达式起初可能难以理解。

应有一个默认值。二元运算符确定从右到左进行归约的这个值。

在算法 allVar 和 all 之间有一点区别。对于空参数包，all 的默认值为 true。

在折叠表达式中，C++17 允许 32 个二元运算符："+ - * / % ^ & | = < > >> += -= *= /= %= ^= &= |= <<= >>= == != <= >= && || .* ->*"

### 语法

其中一些有默认值：

| 运算符 | 符号 | 默认值 |
|---|---|---|
| 逻辑与 | && | 真 |
| 逻辑或 | || | 假 |
| 逗号运算符 | , | 空 |

对于没有默认值的二元运算符，必须指定初始值。你可以为有默认值的二元运算符设置初始值。

如果省略号在参数包左侧，则参数包将从左侧处理。右侧亦然。如果提供了起始值，这也适用。

### 一元折叠

要对指定运算符的参数包进行折叠，会使用一元折叠。一元折叠可分为两种类型：

- 一元左折叠 (... op pack) 具有以下展开形式：

### 语法

```
((Pack1 op Pack2) op ...) op PackN
```

- 右一元折叠 (pack op...) 展开如下：

### 语法

```
Pack1 op (... (Pack (N-1) op PackN))
```

### 示例

```cpp
template<typename... Ts>
int sum(Ts... args)
{
    return (... + args); // Unary left fold
    //return (args + ...); // Unary right fold
    // The two are equivalent if the
    // operator is associative.
    // For +, ((3+2)+1) (Left fold) ==
    // (3+(2+1)) (right fold)
    // For -, (3-2)-1) (left fold) !=
    // (1-(2-1)) (right fold)
}
int result = sum(3, 2, 1);
```

### 二元折叠

二元折叠是带有额外参数的一元折叠。
二元折叠可分为两种类型：

- 二元左折叠—(value op ... op pack)

### 语法

```
(( (Value op Pack1) op Pack2) op ...)
op PackN
```

- 二元右折叠 (pack op ... op value)

### 语法

```
Pack1 op (... op (Pack(N-1) op (PackN
op Value)))
```

### 示例

```cpp
template<typename... Cs>
int removeFrom(int num, Cs... args)
{
 return (num - ... - args); // Binary left fold
 // Due to the lack of operator-
 // associativity, binary right fold
 // cannot be utilised.
}

int res = removeFrom(2100, 3, 20, 18);
```

### 逗号折叠

将特定函数应用于参数包中的每个成员并不罕见。使用 C++11 能够实现的最佳方案是：

### 语法

```cpp
template <class... Cs>
void print_all(std::ostream& os, Cs const&... args) {
    using expander = int[];
    (void)expander{0,
                   { void(os << args), 0 }...
    };
}
```

## 友元关键字

设计良好的类会封装其功能，隐藏其实现，同时提供一个清晰、文档齐全的接口。只要接口保持不变，就可以进行重新设计或修改。

在更复杂的场景中，可能需要多个类相互依赖彼此的实现细节。友元类和函数允许这些对等类访问彼此的细节，而不会危及指定接口的封装和信息隐藏。

### 函数

可以声明任何作为类或结构体友元的函数。如果函数是类的友元，则它可以访问该类的所有受保护和私有成员：

### 示例

```cpp
void friend_function();
void non_friend_function();

class Prihold {
public:
    Prihold(int val) : private_value(val) {}
private:
    int pri_val;
    // Declare function as a friend.
    friend void friend_function();
};

void non_friend_function() {
    Prihold ph(30);
    // Compilation error
    std::cout << ph.pri_val <<
    std::endl;
}

void friend_function() {
    // OK: friends may access private values
    Prihold ph(30);
    std::cout << ph.pri_val <<
    std::endl;
}
```

访问修饰符不影响友元的语义。友元的 public、protected 和 private 语句都相同。

### 方法

```cpp
class Access {
public:
    void private_accesser();
};

class PriHold {
public:
    PriHold(int val) : private_value(val)
    {}

    friend void
    Access::private_accesser();

private:
    int pri_val;
};

void Access::private_accesser() {
    PriHold ph(10);
    std::cout << ph.pri_val << std::endl;
}
```

### 友元类

可以将整个类声明为友元。友元类声明表示友元的每个成员都可以访问声明类的私有和受保护成员：

```cpp
class Access {
public:
    void private_accesser1();
    void private_accesser2();
};

class PriHold {
public:
    PriHold(int val) : private_value(val) {}
    friend class Access;
private:
    int pri_val;
};

void Access::private_accesser1() {
    PriHold ph(20);
    // OK.
    std::cout << ph.pri_val << std::endl;
}

void Access::private_accesser2() {
  PriHold ph(20);
  std::cout << ph.pri_val + 1 << std::endl;
}
```

## 函数重载

在同一作用域中存在多个同名函数，它们仅在签名或所接受的参数上有所不同，这称为函数重载。

### 语法

```cpp
void print(const std::string &str)
{
  std::cout << "This is a string: " <<
  str << std::endl;
}
```

**在函数重载的情况下，返回类型：**
函数不能根据其返回类型进行重载。考虑以下场景：

### 示例

```cpp
std::string getValue()
{
  return "hei";
}

int getValue()
{
  return 0;
}

int y = getValue();
```
