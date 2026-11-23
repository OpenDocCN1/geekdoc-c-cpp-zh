

## const 保护参数

在 C++ 中，你可以将非 const 变量转换为 const 变量。为什么要这样做？它可以在一定程度上防止其他代码修改该变量。如果你正在调用同事编写的函数，并希望确保该函数不会更改你传入的参数的值，你可以告诉同事让函数接受一个 const 参数。如果函数尝试更改参数的值，代码将无法编译。

在以下代码中，string* 在调用 mysteryFunction() 时会自动转换为 const string*。如果 mysteryFunction() 的作者尝试更改传入字符串的值，代码将无法编译。有绕过此限制的方法，但使用它们需要有意识的努力。C++ 仅防止意外更改 const 变量。

```
void mysteryFunction(const string* someString)
{
    *someString = "Test"; // Will not compile
}

int main()
{
    string myString { "The string" };
    mysteryFunction(&myString); // &myString is a string*
}
```

你也可以在原始类型参数上使用 const，以防止在函数体中意外更改它们。例如，以下函数有一个 const 整数参数。在函数体中，你不能修改 param 整数。如果你尝试修改它，编译器将生成错误。

```
void func(const int param) { /* Not allowed to change param... */ }
```

## const 成员函数

const 关键字的第二种用途是将类成员函数标记为 const，防止它们修改类的数据成员。之前介绍的 AirlineTicket 类可以修改为将所有只读成员函数标记为 const。必须在成员函数声明和定义中都添加 const。如果任何 const 成员函数尝试修改 AirlineTicket 的数据成员之一，编译器将发出错误。

```
export class AirlineTicket
{
    public:
    double calculatePriceInDollars() const;
    std::string getPassengerName() const;
    void setPassengerName(std::string name);
    int getNumberOfMiles() const;
    void setNumberOfMiles(int miles);

    bool hasEliteSuperRewardsStatus() const;
    void setHasEliteSuperRewardsStatus(bool status);

    private:
    std::string m_passengerName { "Unknown Passenger" };
    int m_numberOfMiles { 0 };
    bool m_hasEliteSuperRewardsStatus { false };
};

std::string AirlineTicket::getPassengerName() const
{
    return m_passengerName;
}
// Other member functions omitted...
```

> 注意 为遵循 const 正确性原则，建议将不更改对象任何数据成员的成员函数声明为 const。这些成员函数也称为检查器，与非 const 成员函数的修改器相对。

## 引用

专业的 C++ 代码（包括本书中的大部分代码）广泛使用引用。C++ 中的引用是另一个变量的别名。对引用的所有修改都会更改其所引用变量的值。你可以将引用视为隐式指针，省去了获取变量地址和解引用指针的麻烦。或者，你可以将引用视为原始变量的另一个名称。你可以创建独立的引用变量，在类中使用引用数据成员，接受引用作为函数参数，并从函数返回引用。

### 引用变量

引用变量必须在创建时立即初始化，如下所示：

```
int x { 3 };
int& xref { x };
```

将 & 附加到类型上表示该变量是一个引用。它仍然像普通变量一样使用，但在幕后，它实际上是指向原始变量的指针。变量 x 和引用变量 xref 指向完全相同的值，也就是说，xref 只是 x 的另一个名称。如果你通过其中任何一个更改值，更改也会通过另一个显示。例如，以下代码通过 xref 将 x 设置为 10：

```
xref = 10;
```

你不能在类定义之外声明未初始化的引用变量。

```
int& emptyRef; // DOES NOT COMPILE!
```

> 警告 创建引用变量时必须始终对其进行初始化。

### 修改引用

引用始终指向其初始化时所引用的变量；引用一旦创建就不能更改。对于初学 C++ 的程序员来说，语法可能会令人困惑。如果在声明引用时将变量赋给引用，则引用指向该变量。但是，如果之后将变量赋给引用，则引用所指向的变量会更改为被赋值变量的值。引用不会更新为指向该变量。以下是代码示例：

```
int x { 3 }, y { 4 };
int xRef { x };
xRef = y; // Changes value of x to 4. Doesn't make xRef refer to y.
```

你可能会尝试通过在赋值时获取 y 的地址来绕过此限制：

```
xRef = &y; // DOES NOT COMPILE!
```

此代码无法编译。y 的地址是一个指针，但 xRef 被声明为对 int 的引用，而不是对指针的引用。

一些程序员甚至会更进一步，试图绕过引用的预期语义。如果你将一个引用赋给另一个引用，会怎样？难道不会让第一个引用指向第二个引用所指向的变量吗？你可能会想尝试这段代码：

```
int x { 3 }, z { 5 };
int xRef { x };
int zRef { z };
zRef = xRef; // Assigns values, not references
```

最后一条语句不会改变 zRef 所指向的内容。相反，它将 z 的值设置为 3，因为 xRef 指向 x，而 x 是 3。

> 警告 一旦引用被初始化为引用特定变量，你就不能更改引用以引用另一个变量；你只能更改引用所引用变量的值。

### const 引用

将 const 应用于引用通常比将 const 应用于指针更容易，原因有二。首先，引用默认就是 const 的，因为你无法更改它们所引用的内容。因此，无需显式将其标记为 const。其次，你无法创建引用的引用，因此引用通常只有一层间接。获得多层间接的唯一方法是创建指向指针的引用。

因此，当 C++ 程序员提到 const 引用时，他们指的是类似这样的内容：

```
int z;
const int& zRef { z };
zRef = 4; // DOES NOT COMPILE
```

通过对 int& 应用 const，你可以防止对 zRef 进行赋值，如所示。与指针类似，const int& zRef 等价于 int const &zRef。但是请注意，将 zRef 标记为 const 对 z 没有影响。你仍然可以通过直接更改 z 而不是通过引用来修改 z 的值。

除非引用是指向 const 值的，否则你无法创建指向无名值（例如整数字面量）的引用。在以下示例中，unnamedRef 无法编译，因为它是指向常量的非 const 引用。那意味着你可以更改常量 5 的值，这说不通。unnamedRef2 可以工作，因为它是 const 引用，因此你无法例如写 unnamedRef2 = 7。

```
int& unnamedRef1 { 5 }; // DOES NOT COMPILE
const int& unnamedRef2 { 5 }; // Works as expected
```

临时对象也是如此。你无法创建指向临时对象的非 const 引用，但 const 引用是可以的。例如，假设你有以下返回 std::string 对象的函数：

```
string getString() { return "Hello world!"; }
```

你可以创建指向 getString() 调用结果的 const 引用，该引用会使临时 std::string 对象保持存活，直到引用超出作用域：

```
string& string1 { getString() }; // DOES NOT COMPILE
const string& string2 { getString() }; // Works as expected
```

### 指针的引用和引用的指针

你可以创建任何类型的引用，包括指针类型。以下是指向 int 的指针的引用示例：

```
int* intP { nullptr };
int*& ptrRef { intP };
ptrRef = new int;
*ptrRef = 5;
delete ptrRef; ptrRef = nullptr;
```

语法有点奇怪；你可能不习惯看到 * 和 & 紧挨着。但是，语义很简单：ptrRef 是 intP 的引用，而 intP 是指向 int 的指针。修改 ptrRef 会更改 intP。指针的引用很少见，但偶尔也很有用，如本章后面“引用参数”部分所述。

获取引用的地址会得到引用所引用变量的地址。以下是示例：

```
int x { 3 };
int& xRef { x };
int* xPtr { &xRef }; // Address of a reference is pointer to value.
*xPtr = 100;
```

这段代码通过获取指向 x 的引用的地址，使 xPtr 指向 x。将 100 赋给 *xPtr 会将 x 的值更改为 100。编写比较 xPtr == xRef 无法编译，因为类型不匹配；xPtr 是指向 int 的指针，而 xRef 是 int 的引用。比较 xPtr == &xRef 和 xPtr == &x 都可以无错误编译，并且都为真。

最后，请注意，你不能声明引用的引用或指向引用的指针。例如，int& & 和 int*& 都不允许。

### 结构化绑定和引用

结构化绑定在本章前面介绍过。给出的示例之一如下：

```
pair myPair { "hello", 5 };
auto [theString, theInt] { myPair }; // Decompose using structured bindings
```

