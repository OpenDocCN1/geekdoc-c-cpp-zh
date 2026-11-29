

template<typename T>
void memcpy(T* to, const T* from, int count)
{
    if (is_pod<T>::value)
        memcpy(to, from, count * sizeof(T));
    else
        for (int i = 0; i < count; ++i)
            to[i] = from[i];
}

`is_pod` 是标准库中的类型属性断言（§35.4.1），定义于 `<type_traits>`，允许我们在代码中询问“是否是 POD？”。关于 `is_pod<T>` 最好的一点是，它让我们无需记住 POD 的精确规则。

请注意，添加或移除非默认构造函数不会影响布局或性能（在 C++98 中情况并非如此）。

如果你渴望成为一名“语言律师”，请研究标准中的布局和平凡性概念（§iso.3.9, §iso.9），并尝试思考它们对程序员和编译器编写者的影响。这样做或许能治愈你的这种冲动，但在它消耗掉你太多时间之后。

## 8.2.7 字段

使用整个字节（一个 `char` 或 `bool`）来表示二进制变量似乎有些奢侈——例如，一个开/关开关——但 `char` 是 C++ 中可以独立分配和寻址的最小对象（§7.2）。不过，可以将多个这样的微小变量捆绑为 `struct` 中的 `fields`。字段通常称为 _位字段_。通过指定成员占据的位数来定义字段。允许无名字段。它们不影响有名字段的含义，但可以以某种机器相关的方式改善布局：

```
struct PPN {
    unsigned int PPN : 22;    // Page Frame Number
    int : 3;            // Unused
    unsigned int CCA : 3;    // Cache Coherency Algorithm
    bool nonreachable : 1;
    bool dirty : 1;
    bool valid : 1;
    bool global : 1;
};
```

此示例还说明了字段的另一主要用途：为外部强加的布局命名。字段必须是整型或枚举类型（§6.2.1）。不可能获取字段的地址。除此之外，它可以像其他变量一样使用。请注意，`bool` 字段确实可以由单个位表示。在操作系统内核或调试器中，类型 PPN 可能会这样使用：

```
void part_of_VM_system(PPN* p)
{
    // ...
    if (p->dirty) {  // contents changed
    // copy to disk
    p->dirty = 0;
    }
}
```

令人惊讶的是，使用字段将多个变量打包到一个字节中并不一定能节省空间。它节省了数据空间，但在大多数机器上，操作这些变量所需的代码大小会增加！已知当二进制变量从位字段转换为字符时，程序大小会显著缩小！此外，访问 char 或 int 通常比访问字段快得多。字段仅仅是使用按位逻辑运算符（§11.1.1）从字的一部分提取信息并向其中插入信息的便捷简写。

## 8.3 联合体

联合体是一种结构体，其中所有成员都分配在同一地址，因此联合体只占用其最大成员所需的空间。自然，联合体一次只能保存一个成员的值。例如，考虑一个保存名称和值的符号表项：

```
enum Type { str, num };

struct Entry {
    char* name;
    Type t;
    char* s;  // use s if t==str
    int i;  // use i if t==num
};

void f(Entry* p)
{
    if (p->t == str)
        cout << p->s;
    // ...
}
```

成员 s 和 i 永远不能同时使用，因此空间被浪费。可以通过指定两者都应是联合体的成员来轻松恢复，如下所示：

```
union Value {
    char* s;
    int i;
};
```

语言不会跟踪联合体中保存的是哪种类型的值，因此程序员必须自行跟踪：

```
struct Entry {
    char* name;
    Type t;
    Value v; // use v.s if t==str; use v.i if t==num
};

void f(Entry* p)
{
    if (p->t == str)
        cout << p->v.s;
    // ...
}
```

为了避免错误，可以封装联合体，以便保证类型字段与联合体成员访问之间的对应关系（§8.3.2）。

联合体有时被滥用于“类型转换”。这种滥用主要由那些在没有显式类型转换设施的语言中接受训练的程序员所实践，因此需要“作弊”。例如，下面的代码仅通过假设按位等价就“转换”了 int 到 int*：

```
union Fudge {
    int i;
    int* p;
};

int* cheat(int i)
{
    Fudge a;
    a.i = i;
    return a.p;    // bad use
}
```

这根本不是真正的转换。在某些机器上，int 和 int* 占用的空间不同，而在其他机器上，没有整数可以具有奇数地址。这种联合体的用法是危险的且不可移植的。如果你需要这种本质上丑陋的转换，请使用显式类型转换运算符（§11.5.2），以便读者能看出发生了什么。例如：

```
int* cheat2(int i)
{
    return reinterpret_cast<int*>(i);   // obviously ugly and dangerous
}
```

在这里，至少编译器有机会在对象大小不同时警告你，而这样的代码会格外显眼。

使用联合体对于数据紧凑性以及由此带来的性能可能是必不可少的。然而，大多数程序使用联合体并不会带来多大改进，而且联合体相当容易出错。因此，我认为联合体是一个被过度使用的特性；尽可能避免使用它们。

### 8.3.1 联合体和类

许多非平凡的 `unions` 有一个成员远大于最常用的成员。因为 `union` 的大小至少等于其最大成员的大小，所以会浪费空间。这种浪费通常可以通过使用一组派生类（§3.2.2，第 20 章）而不是 `union` 来消除。

从技术上讲，`union` 是一种 `struct`（§8.2），而 `struct` 又是一种 `class`（第 16 章）。然而，为类提供的许多设施对联合体不相关，因此对 `unions` 施加了一些限制：

- [1] `union` 不能有虚函数。
- [2] `union` 不能有引用类型的成员。
- [3] `union` 不能有基类。
- [4] 如果 `union` 具有一个带有用户定义构造函数、拷贝操作、移动操作或析构函数的成员，则该特殊函数对于该 `union` 是 `deleted`（§3.3.4, §17.6.4）的；也就是说，它不能用于 `union` 类型的对象。
- [5] `union` 中最多只有一个成员可以有类内初始化器（§17.4.4）。
- [6] `union` 不能用作基类。

这些限制防止了许多微妙的错误并简化了 `unions` 的实现。后者很重要，因为使用 `unions` 通常是一种优化，我们不希望强加“隐藏成本”来妥协这一点。

从带有构造函数（等等）的成员的 `union` 中 `deleted` 构造函数（等等）的规则，使简单的 `unions` 保持简单，并迫使程序员在需要时提供复杂的操作。例如，由于 `Entry` 没有带有构造函数、析构函数或赋值的成员，我们可以自由地创建和复制 `Entry`。例如：

```
void f1(Entry a)
{
  Entry b = a;
};
```

对更复杂的 `union` 这样做会导致实现困难或错误：

```
union U {
  int m1;
  complex<double> m2;       // complex has a constructor
  string m3;                // string has a constructor (maintaining a serious invariant)
};
```

要复制一个 `U`，我们必须决定使用哪个复制操作。例如：

```
void f2(U x)
{
  U u;
  U u2 = x;                 // error: which copy constructor?
  u.m1 = 1;                 // assign to int member
  string s = u.m3;         // disaster: read from string member
  return;                   // error: which destructors are called for x, u, and u2?
}
```

写入一个成员然后读取另一个成员是非法的，但人们仍然这样做（通常是出于错误）。在这种情况下，`string` 复制构造函数将以无效参数被调用。它是

