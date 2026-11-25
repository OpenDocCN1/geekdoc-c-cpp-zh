

## Workshop

现在你已经了解指针，可以回答几个问题并完成一些练习，以巩固你的知识。

## Quiz

- 1. 初始化指针时，0 和 NULL 有什么区别？
- A. NULL 创建一个空指针。
- B. 0 创建一个空指针。
- C. 两者都创建空指针。

- 2. 当你使用完堆空间后不释放它，这叫什么？
- A. 内存泄漏
- B. 内存空洞
- C. 内存故障

- 3. 如何释放用 new 分配的内存？
- A. return
- B. delete
- C. *

## Answers

- 1. C. 0 和 NULL 都将指针初始化为地址零，使其成为空指针。使用 NULL 更清晰，因为它显然是一个指针，而 0 在 C++ 中有许多其他用途。当受支持时，新常量 nullptr 应该用于替代 0 或 NULL。

- 2. A. 内存泄漏。程序继续根据需要分配新空间，但可用内存越来越少。

- 3. B. 使用 delete 关键字。一旦你处理完堆上变量的内容，最好立即删除它。

## Activities

- 1. 修改 PointerCheck 程序，将 yourAge 和 *pAge 相乘，并将结果存储在新变量中。显示该变量。思考编译器如何区分乘法 * 运算符和解引用 pAge 的 *。

- 2. 进一步修改 PointerCheck，使用解引用指针 *pAge 来更改 myAge 或 yourAge 的内容。

要查看这些活动的解决方案，请访问本书网站 http://cplusplus.cadenhead.org。

## Developing Advanced Pointers

### 本小时你将学到：

- 如何在堆上创建对象
- 如何有效地使用指针
- 如何在使用指针时防止内存问题

### 在堆上创建对象

C++ 程序员可用的最强大的工具之一是使用指针直接操作计算机内存的能力。

正如你可以创建指向整数的指针一样，你可以创建指向任何对象的指针。如果你声明了类型 Cat 的对象，你可以声明指向该类的指针并在堆上实例化一个 Cat 对象，就像你可以在栈上创建一个一样。语法与整数相同：

```
Cat *pCat = new Cat;
```

这调用默认构造函数——不带参数的构造函数。每当在栈上或堆上创建对象时，都会调用构造函数。

### 删除对象

当你对指向堆上对象的指针调用 delete 时，在释放内存之前会调用对象的析构函数。这为你的类提供了清理的机会，就像它对销毁的栈上对象所做的那样。

清单 11.1 中的 HeapCreator 程序展示了如何在堆上创建和删除对象。

### 清单 11.1 HeapCreator.cpp 的完整文本

```
1: #include <iostream>
2:
3: class SimpleCat
4: {
5:   public:
6:     SimpleCat();
7:     ~SimpleCat();
8:   private:
9:     int itsAge;
10: };
11:
12: SimpleCat::SimpleCat()
13: {
14:   std::cout << "Constructor called\n";
15:   itsAge = 1;
16: }
17:
18: SimpleCat::~SimpleCat()
19: {
20:   std::cout << "Destructor called\n";
21: }
22:
23: int main()
24: {
25:   std::cout << "SimpleCat Frisky ...\n";
26:   SimpleCat Frisky;
27:   std::cout << "SimpleCat *pRags = new SimpleCat ...\n";
28:   SimpleCat *pRags = new SimpleCat;
29:   std::cout << "delete pRags ...\n";
30:   delete pRags;
31:
32:   std::cout << "Exiting, watch Frisky go ...\n";
33:   return 0;
34: }
```

程序显示以下输出：

```
SimpleCat Frisky ...
Constructor called
SimpleCat *pRags = new SimpleCat ...
Constructor called
delete pRags ...
Destructor called
Exiting, watch Frisky go ...
Destructor called
```

第 3-10 行声明了精简版类 SimpleCat。在第 26 行，Frisky 在栈上创建，导致构造函数被调用。在第 29 行，pRags 指向的 SimpleCat 在堆上创建；构造函数再次被调用。在第 32 行，对 pRags 调用 delete，析构函数被调用。当函数结束时，Frisky 超出作用域，析构函数被调用。

### 使用指针访问数据成员

你使用点运算符 (.) 访问局部创建的 Cat 对象的数据成员和函数。要访问堆上的 Cat 对象，你必须解引用指针并对指针指向的对象调用点运算符。因此，要访问 GetAge 成员函数，你编写以下内容：

```
(*pRags).GetAge();
```

使用括号是为了确保在访问 GetAge() 之前先解引用 pRags。

由于这很麻烦，C++ 提供了用于间接访问的简写运算符：箭头运算符 ->，即输入连字符 (-) 后紧跟大于号 (>)。C++ 将其视为单个符号。

清单 11.2 中的 HeapAccessor 程序演示了访问在堆上创建的对象的成员变量和函数。

### 清单 11.2 HeapAccessor.cpp 的完整文本

```
1: #include <iostream>
2:
3: class SimpleCat
4: {
5:   public:
6:     SimpleCat() { itsAge = 2; }
7:     ~SimpleCat() {}
8:     int GetAge() const { return itsAge; }
9:     void SetAge(int age) { itsAge = age; }
10:   private:
11:     int itsAge;
12: };
13:
14: int main()
15: {
16:   SimpleCat *Frisky = new SimpleCat;
17:   std::cout << "Frisky is " << Frisky->GetAge()
18:       << " years old" << "\n";
19:
20:   Frisky->SetAge(5);
21:   std::cout << "Frisky is " << Frisky->GetAge()
22:       << " years old\n";
23:     delete Frisky;
24:     return 0;
25: }
26: 
```

HeapAccessor 产生以下输出：

```
Frisky is 2 years old
Frisky is 5 years old
```

在第 16 行，一个 SimpleCat 对象在堆上实例化。默认构造函数将其年龄设置为 2，GetAge() 成员函数在第 17 行被调用。由于这是一个指针，箭头运算符 -> 用于访问成员数据和函数。在第 20 行，调用 SetAge() 函数，GetAge() 再次在第 21 行被访问。

### 堆上的成员数据

类的一个或多个数据成员可以是指向堆上对象的指针。内存可以在类构造函数或其函数之一中分配，并可以在其析构函数中删除，如清单 11.3 中的 DataMember 程序所示。

### 清单 11.3 DataMember.cpp 的完整文本

```
1: #include <iostream>
2:
3: class SimpleCat
4: {
5:   public:
6:     SimpleCat();
7:     ~SimpleCat();
8:     int GetAge() const { return *itsAge; }
9:     void SetAge(int age) { *itsAge = age; }
10:
11:     int GetWeight() const { return *itsWeight; }
12:     void setWeight(int weight) { *itsWeight = weight; }
13:
14:   private:
15:     int *itsAge;
16:     int *itsWeight;
17: };
18:
19: SimpleCat::SimpleCat()
20: {
21:     itsAge = new int(2);
22:     itsWeight = new int(5);
23: }
24:
25: SimpleCat::~SimpleCat()
26: {
27:     delete itsAge;
28:     delete itsWeight;
29: }
30:
31: int main()
32: {
33:     SimpleCat *Frisky = new SimpleCat;
34:     std::cout << "Frisky is " << Frisky->GetAge()
35:         << " years old\n";
36:
37:     Frisky->SetAge(5);
38:     std::cout << "Frisky is " << Frisky->GetAge()
39:         << " years old\n";
40:
41:     delete Frisky;
42:     return 0;
43: }
```

该程序产生以下输出：

```
Frisky is 2 years old
Frisky is 5 years old
```

类 SimpleCat 有两个成员变量——两者都是指向整数的指针。构造函数（第 19-23 行）将指针初始化为堆上的内存和默认值。

析构函数（第 25-29 行）清理分配的内存。由于这是析构函数，将这些指针赋值为 NULL 没有意义，因为它们将不再可访问。这是打破已删除指针应赋值为 NULL 规则的安全位置之一，尽管遵循该规则也没有坏处。

调用函数——在此例中为 main()——不知道 itsAge 和 itsWeight 是指向堆上内存的指针。main() 继续调用 GetAge() 和 SetAge()，内存管理的细节隐藏在类的实现中，正如应该的那样。

当在第 41 行删除 Frisky 时，其析构函数被调用。析构函数删除每个成员指针。如果这些指针反过来指向其他用户定义类的对象，它们的析构函数也会被调用。

这是编写自己的析构函数而不是使用编译器默认析构函数的绝佳示例。默认情况下，第 27 行和第 28 行的 delete 语句不会发生。如果没有这些 delete，对象会随着第 41 行的 delete 消失（包括指向堆的指针）——但堆本身上的条目不会消失。如果没有析构函数，就会发生内存泄漏。

