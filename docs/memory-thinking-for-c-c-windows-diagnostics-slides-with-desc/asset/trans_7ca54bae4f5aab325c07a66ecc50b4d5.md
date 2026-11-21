

![](img/59e32c1da541051aee481c0c7a058a67_93_0.png)

解引用未初始化的指针可能会导致未定义行为，最可能是访问违规从而导致崩溃。

代码示例：

```
MyStruct *pMyStruct;
MyStruct myStruct = *pMyStruct;
```

![](img/59e32c1da541051aee481c0c7a058a67_94_0.png)

结构体的内存可以动态分配，然后释放，但如果指针没有被重置为某个容易检查的值（例如 0），那么我们就会得到一个悬空指针，对其解引用会导致未定义行为，可能进一步导致数据损坏。

代码示例：

```
MyStruct *pMyStruct = new MyStruct;
delete pMyStruct;

MyStruct myStruct = *pMyStruct;
```

## 指向结构体的指针的指针

```
MyStruct *pMyStruct = &myStruct;
MyStruct **ppMyStruct = &myStruct;
```

![](img/59e32c1da541051aee481c0c7a058a67_95_0.png)

我们还可以拥有指向结构体的指针的指针，以此类推，获取值时需要进行双重甚至更多层解引用。我们将在后面讨论向函数传递参数时，了解为什么需要双重指针。

代码示例：

```
MyStruct *pMyStruct = &myStruct;
MyStruct **ppMyStruct = &pMyStruct;
```

![](img/59e32c1da541051aee481c0c7a058a67_96_0.png)

这里展示了双重解引用的示例。请注意匈牙利命名法的一个示例。

代码示例：

```
MyStruct *pMyStruct = *ppMyStruct;
MyStruct myStruct = *pMyStruct;
myStruct = **ppMyStruct;
```

![](img/59e32c1da541051aee481c0c7a058a67_97_0.png)

现在，我们来看看结构体的内存表示。

## 地址与结构体

```
struct OuterStruct
{
    int field1;
    struct InnerStruct1
    {
        int field1;
        int field2;
    } field2;
    struct InnerStruct2
    {
        int field;
    } field3;
} myStruct;
```

![](img/59e32c1da541051aee481c0c7a058a67_98_0.png)

内存中的结构体是内存单元的顺序集合；有些可能是多列的或本身就是子结构体。结构体的每个部分，即其成员或结构体字段，除了结构体的整体地址外，还有自己的地址。

与内存图对应的代码示例：

```
struct OuterStruct
{
    int field1;
    struct InnerStruct1
    {
        int field1;
        int field2;
    } field2;
    struct InnerStruct2
    {
        int field;
    } field3;
} myStruct;
```

## 结构体字段访问

![](img/59e32c1da541051aee481c0c7a058a67_99_0.png)

当我们拥有一个结构体值时，此示例展示了字段地址和访问方式。

与内存图对应的代码示例：

```
&myStruct;         // 2ab1004
&myStruct.field1;  // 2ab1004
myStruct.field1;   // ffffffff
&myStruct.field2;  // 2ab1008
&myStruct.field2.field1; // 2ab1008
myStruct.field2.field1;  // 2ab1010
&myStruct.field2.field2; // 2ab100c
myStruct.field2.field2;  // 2ab100c
&myStruct.field3;        // 2ab1010
&myStruct.field3.field;  // 2ab1010
myStruct.field3.field;   // 0
```

![](img/59e32c1da541051aee481c0c7a058a67_100_0.png)

结构体有自己的地址。指向结构体的指针是包含该地址的内存单元。它也有自己的地址。

与内存图对应的代码示例：

```
OuterStruct *pMyStruct = &myStruct;
myStruct;     // 2ab1004
pMyStruct;    // 2ab1004
&pMyStruct;   // 2ab1216
```

## 指向结构体字段的指针

![](img/59e32c1da541051aee481c0c7a058a67_101_0.png)

当我们拥有指向结构体值的指针时，此示例展示了字段地址和访问方式。

与内存图对应的代码：

```
pMyStruct;        // 2ab1004
&pMyStruct->field1; // 2ab1004
pMyStruct->field1; // ffffffff
&pMyStruct->field2; // 2ab1008
pMyStruct->field2.field1; // 2ab1008
pMyStruct->field2.field1; // 2ab1010
pMyStruct->field2.field2; // 2ab100c
pMyStruct->field2.field2; // 2ab100c
&pMyStruct->field3; // 2ab1010
&pMyStruct->field3.field; // 2ab1010
pMyStruct->field3.field; // 0
```

### 结构体继承

```
struct Base
{
    int field;
};
struct Derived : Base
{
    int field;
    int field2;
} myDerived;
myDerived.field;
myDerived.Base::field;
Base *pMyBase = &myDerived;
pMyBase->field;
```

![](img/59e32c1da541051aee481c0c7a058a67_102_0.png)

结构体可以从其他结构体继承字段。在字段名相同的情况下，派生结构体会隐藏基础结构体的字段，但可以通过显式的基础结构体名称限定来访问：

```
struct Base
{
    int field;
};
struct Derived : Base
{
    int field;
    int field2;
} myDerived;
myDerived.field;
myDerived.Base::field;
Base *pMyBase = &myDerived;
pMyBase->field;
```

### 结构体切片

```cpp
struct Base
{
    int field;
};

struct Derived : Base
{
    int field2;
} myDerived = { 0 };

Base myBase = myDerived;
myDerived = myBase;
myDerived = static_cast<Derived>(myBase);

Base *pMyBase = &myDerived;
Derived *pMyDerived = pMyBase;
Derived *pMyDerived = static_cast<Derived *>(pMyBase);
```

可以将派生结构体复制到基础结构体变量，但在这种情况下，前者的内容会被切片，因为基础结构体占用的内存较少。相反，从基础结构体到派生结构体默认是被禁止的，因为编译器不知道如何填充新的仅派生字段。然而，可以通过静态转换强制执行，此时派生字段会用现有的相邻内存内容填充，这些内容可能是完全随机的。同样的向下转换也可以在指针之间进行，但当我们稍后尝试解引用指向派生结构体的目标指针时，可能会得到随机数据。

代码示例：

```cpp
struct Base
{
    int field;
};
struct Derived : Base
{
    int field2;
} myDerived { 0 };

Base myBase = myDerived;
myDerived = myBase;
myDerived = static_cast<Derived>(myBase);

Base *pMyBase = &myDerived;
Derived *pMyDerived = pMyBase;
Derived *pMyDerived = static_cast<Derived *> (pMyBase);
```

### 继承访问级别

```cpp
struct Base
{
    int field;
};
struct Derived : private Base
{
    int field;
    int field2;
}myDerived;
myDerived.field;
myDerived.Base::field;
Base *pMyBase = &myDerived;
pMyBase->field;
```

可以进行私有继承。在这种情况下，基础结构体的字段从外部不可访问，即使使用显式限定也是如此。

代码示例：

```cpp
struct Base
{
    int field;
};
struct Derived : private Base
{
    int field;
    int field2;
}myDerived;
myDerived.field;
myDerived.Base::field;
Base *pMyBase = &myDerived;
pMyBase->field;
```

![](img/59e32c1da541051aee481c0c7a058a67_106_0.png)

同样，结构体和类几乎是等价的，除了默认的继承访问权限（以及字段访问权限），结构体默认为 public，类默认为 private。类需要显式指定 public 访问权限。本培训不讨论 protected 访问权限，在查看已构建代码时进行内存思考时，它实际上并不相关。

代码示例：

| `struct Base` | `class Base` |
|---|---|
| `{` | `{` |
| ` public:` | ` public:` |
| ` // int field;` | ` int field;` |
| ` };` | ` };` |
| `struct Derived : Base // (public)` | `class Derived : public Base // (private)` |
| `{` | `{` |
| ` // ...` | ` // ...` |
| ` };` | ` }; |

## 内部结构体对齐

```
struct Struct
{
    bool field1;
    short field2;
    long long field3;
} myStruct;

0:000> dt Struct
Struct
   +0x000 field1         : Bool
   +0x002 field2         : Int2B
   +0x008 field3         : Int8B

#pragma pack(1)
struct StructPacked
{
    bool field1;
    short field2;
    long long field4;
} myStructPacked;

0:000> dt StructPacked
StructPacked
   +0x000 field1         : Bool
   +0x001 field2         : Int2B
   +0x003 field4         : Int8B
```

字段可能会根据其默认类型对齐进行对齐，这可能会引入间隙，从而增加整体结构体大小。

与 WinDbg 输出对应的代码示例：

```
struct Struct
{
    bool field1;
    short field2;
    long long field3;
} myStruct;

#pragma pack(1)
struct StructPacked
{
    bool field1;
    short field2;
    long long field4;
} myStructPacked;
```

