

| | |
|---|---|
| T[N] | 固定大小的内置数组：N个类型T的连续元素；无size()或其他成员函数 |
| array<T,N> | N个类型T连续元素的固定大小数组；类似内置数组，但解决了大多数问题 |
| basic_string<C,Tr,A> | 类型C的连续分配字符序列，带有文本操作（如连接 + 和 +=）；basic_string通常经过优化，短字符串无需使用自由存储（§19.3.3） |
| string | basic_string<char> |
| u16string | basic_string<char16_t> |
| u32string | basic_string<char32_t> |
| wstring | basic_string<wchar_t> |
| valarray<T> | 带有向量运算的数值向量，但有限制以鼓励高性能实现；仅在进行大量向量运算时使用 |
| bitset<N> | N位的集合，带有集合运算，如 & 和 |
| vector<bool> | vector<T>的特化版本，位存储紧凑 |

对于basic_string，A是分配器（§34.4），Tr是字符特性（§36.2.2）。

当有选择时，优先使用容器（如vector、string或array），而非数组。隐式的数组到指针转换以及需要记住内置数组大小是错误的主要来源（例如，参见§27.2.1）。

优先使用标准字符串，而非其他字符串和C风格字符串。C风格字符串的指针语义意味着笨拙的表示法和程序员的额外工作，并且是错误的主要来源（例如内存泄漏）（§36.3.1）。

## 31.2.1 容器表示

标准未为标准容器规定特定的表示方式。相反，标准指定了容器接口和一些复杂度要求。实现者将选择合适且常常经过巧妙优化的实现来满足通用要求和常见用途。除了操作元素所需的内容外，这样的“句柄”还将持有一个分配器（§34.4）。

对于vector，元素数据结构最可能是数组：

![](img/998771956065977f4779cce408a47b13_902_0.png)

vector将持有指向元素数组的指针、元素数量以及容量（当前分配但未使用的槽位数量）或等价物（§13.6）。

list最可能由指向元素的链接序列及元素数量表示：

![](img/998771956065977f4779cce408a47b13_903_0.png)

forward_list最可能由指向元素的链接序列表示：

![](img/998771956065977f4779cce408a47b13_903_1.png)

map最可能实现为指向(key,value)对的（平衡）节点树：

![](img/998771956065977f4779cce408a47b13_903_2.png)

unordered_map最可能实现为哈希表：

![](img/998771956065977f4779cce408a47b13_903_3.png)

string可能按§19.3和§23.2概述的方式实现；即，对于短字符串，字符存储在字符串句柄本身中，而对于长字符串，元素连续存储在自由存储上（如vector元素）。与vector类似，字符串可以扩展到分配的“空闲空间”中，以避免重复重新分配：

![](img/998771956065977f4779cce408a47b13_904_0.png)

像内置数组（§7.3）一样，array只是一个元素序列，没有句柄：

![](img/998771956065977f4779cce408a47b13_904_1.png)

这意味着局部数组不使用任何自由存储（除非在那里分配），而类的数组成员不隐含任何自由存储操作。

## 31.2.2 元素要求

要成为容器的元素，对象必须属于一种类型，该类型允许容器实现复制或移动它，并交换元素。如果容器使用复制构造函数或复制赋值复制元素，则复制结果必须是一个等价对象。这大致意味着，你可以针对对象值设计的任何相等性测试都必须认为副本等于原件。换句话说，复制元素的工作方式必须类似于普通int的复制。同样，移动构造函数和移动赋值必须具有常规定义和移动语义（§17.5.1）。此外，必须能够以通常语义交换()元素。如果一种类型具有复制或移动，标准库swap()将可用。

元素要求的细节分散在标准中，相当难以阅读（§iso.23.2.3, §iso.23.2.1, §iso.17.6.3.2），但基本上，容器可以持有具有常规复制或移动操作的类型的元素。许多基本算法，如copy()、find()和sort()，只要满足作为容器元素的要求以及算法的特定要求（例如元素有序；§31.2.2.1），就会正常工作。

标准容器规则的一些违规行为可以由编译器检测到，但其他一些不能，并可能导致意外行为。例如，抛出异常的赋值操作可能会留下部分复制的元素。这是一种糟糕的设计（§13.6.1），并且因未提供基本保证（§13.2）而违反了标准规则。处于无效状态的元素日后可能会造成严重麻烦。

当复制对象不合理时，一种替代方案是将对象指针而非对象本身放入容器中。最明显的例子是多态类型（§3.2.2, §20.3.2）。例如，我们使用vector<unique_ptr<Shape>>或vector<Shape*>，而不是vector<Shape>，以保留多态行为。

### 31.2.2.1 比较

关联容器要求其元素可以排序。许多可应用于容器的操作也是如此（例如，sort()和merge()）。默认情况下，使用<运算符来定义顺序。如果<不合适，程序员必须提供替代方案（§31.4.3, §33.4）。排序标准必须定义严格弱序。非正式地说，这意味着小于和相等（如果定义）都必须具有传递性。也就是说，对于排序标准cmp（将其视为“小于”），我们要求：

- [1] 非自反性：cmp(x,x) 为假。
- [2] 反对称性：cmp(x,y) 意味着 !cmp(y,x)。
- [3] 传递性：如果 cmp(x,y) 和 cmp(y,z)，则 cmp(x,z)。
- [4] 等价的传递性：定义 equiv(x,y) 为 !cmp(x,y)&&!cmp(y,x)。如果 equiv(x,y) 和 equiv(y,z)，则 equiv(x,z)。

最后一条规则允许我们在需要==时将相等性（x==y）定义为!(cmp(x,y)||cmp(y,x))。需要比较的标准库操作有两个版本。例如：

```
template<typename Ran>
void sort(Ran first, Ran last); // use < for comparison
template<typename Ran, typename Cmp>
void sort(Ran first, Ran last, Cmp cmp); // use cmp
```

第一个版本使用<，第二个版本使用用户提供的比较cmp。例如，我们可能决定使用不区分大小写的比较来排序水果。我们通过定义一个函数对象（§34.3, §19.2.2）来实现这一点，该对象在为一对字符串调用时执行比较：

```
class Nocase { // case-insensitive string compare
public:
bool operator()(const string&, const string&) const;
};
```

```
bool Nocase::operator()(const string& x, const string& y) const
{ // return true if x is lexicographically less than y, not taking case into account
auto p = x.begin();
auto q = y.begin();
while (p!=x.end() && q!=y.end() && toupper(*p)==toupper(*q)) {
++p;
++q;
}
if (p == x.end()) return q == y.end();
if (q == y.end()) return false;
return toupper(*p) < toupper(*q);
}
```

我们可以使用该比较标准调用sort()。考虑：

```
fruit:
apple pear Apple Pear lemon
```

使用sort(fruit.begin(), fruit.end(), Nocase())排序将产生类似如下结果：

```
fruit:
Apple apple lemon Pear pear
```

假设大写字母在小写字母之前的字符集，普通sort(fruit.begin(), fruit.end())将给出：

```
fruit:
Apple Pear apple lemon pear
```

注意，C风格字符串（即const char*）上的<比较指针值（§7.4）。因此，如果将C风格字符串用作键，关联容器的工作方式将不符合大多数人的预期。为了使它们正常工作，必须使用基于字典序的小于运算。例如：

```
struct Cstring_less {
 bool operator()(const char* p, const char* q) const { return strcmp(p,q)<0; }
 };
```

```
map<char*, int, Cstring_less> m; // map that uses strcmp() to compare const char* keys
```

### 31.2.2.2 其他关系运算符

默认情况下，容器和算法在需要进行小于比较时使用<。当默认值不合适时，程序员可以提供比较标准。但是，没有提供传递相等性测试的机制。相反，当程序员提供比较cmp时，相等性通过两次比较来测试。例如：

```
if (x == y) // not done where the user supplied a comparison
```

```
if (!cmp(x, y) && !cmp(y, x)) // do where the user supplied a comparison cmp
```

这使用户无需为每种用作关联容器值类型或由使用比较的算法使用的类型提供相等操作。这可能看起来代价高昂，但库并不经常检查相等性，在大约50%的情况下只需要一次cmp调用，并且编译器通常可以优化掉双重检查。

使用由小于（默认<）定义的等价关系，而不是相等性（默认==），也有实际用途。例如，关联容器（§31.4.3）使用等价测试(!cmp(x,y)||!cmp(y,x))来比较键。这意味着等价键不必相等。

例如，一个multimap（§31.4.3）如果使用不区分大小写的比较作为其比较标准，将把字符串Last、last、last和last视为等价，尽管字符串的==认为它们不同。这允许我们在排序时忽略我们认为无关紧要的差异。

如果相等性（默认==）始终与等价测试(!cmp(x,y)||!cmp(y,x))（默认cmp为<）给出相同的结果，则我们说我们有一个全序。

给定<和==，我们可以轻松构造其余常用比较。标准库在命名空间std::rel_ops中定义它们，并在<utility>（§35.5.3）中呈现它们。

