

请注意，如前一章所述，C要求我们使用指针表示法来定义函数变量、类型和参数，但随后并不要求我们执行任何解引用（这是为了区分函数定义和函数类型）。

当然，函数式语言也有非常通用的此类机制。例如，在ML中，我们可以像下面这样定义函数类型，如之前的代码片段所示：

```
type IntFunction = int -> int;
```

并且我们可以以类似于之前C代码的方式使用它：

```
fun square (x: int) = x * x;
val f = square;
fun evaluate (g: IntFunction, value: int) = g value;
...
evaluate(f,3); (* evaluates to 9 *)
```

在Ada95中，我们也可以编写函数参数和类型。以下是Ada95中的evaluate函数示例：

```
type IntFunction is
  access function (x:integer) return integer;
-- "access" means pointer in Ada
function square (x: integer) return integer is
begin
  return x * x;
end square;
function evaluate (g: IntFunction; value: integer) return integer is
begin
  return g(value);
end evaluate;
f : IntFunction := square'Access;
-- note use of access attribute to get pointer to square
...
evaluate(f,3); -- evaluates to 9
```

相比之下，大多数纯面向对象语言，如Java和Smalltalk，没有函数变量或参数。这些语言关注对象而非函数。

函数变量和参数的格式和空间分配取决于指向表示函数的代码所需的地址大小以及语言所需的运行时环境。有关更多详细信息，请参见第10章。

### 8.3.5 指针和递归类型

不对应集合操作的类型构造器是引用或指针构造器，它构造指向指定类型的所有地址的集合。在C中，声明

```
typedef int* IntPtr;
```

构造存储整数的所有地址的类型。如果x是IntPtr类型的变量，则可以对其进行解引用以获取整数类型的值：*x = 10将整数值10赋给x给出的位置。当然，x必须事先被赋予一个有效地址；这通常通过动态调用分配函数（如C中的malloc）来完成。（指针变量在第7章中讨论过。）

Ada中的相同声明如下：

```
type IntPtr is access integer;
```

在执行自动内存管理的语言中，指针是隐式的。例如，在Java中，所有对象都是隐式指针，它们被显式分配（使用类似C++的new运算符），但由垃圾收集器自动释放。像Scheme、ML或Haskell这样的函数式语言也对数据使用隐式指针，但分配和释放都是自动完成的，因此没有指针语法（也没有new操作）。

有时，语言会区分指针和引用，引用是系统控制下的对象地址，不能作为值使用或以任何方式操作（尽管可以复制），而指针可以作为值使用并由程序员操作（包括可能对其使用算术运算符）。从这个意义上说，Java中的指针实际上是引用，因为，除了复制和new操作外，它们都受系统控制。C++可能是唯一同时存在指针和引用的语言，尽管两者关系有些微妙。在C++中，引用类型是通过后缀&运算符创建的，不要与返回指针的前缀取地址&运算符混淆。例如：

```
double r = 2.3;
double& s = r; // s is a reference to r - C++ only!
s += 1; // r and s are now both 3.3
cout << r << endl; // prints 3.3
```

这也可以在C++中（也适用于C）使用指针来实现：

```
double r = 2.3;
double* p = &r; // p has value = address of r
*p += 1; // r is 3.3
cout << r << endl; // prints 3.3
```

C++中的引用本质上是常量指针，每次使用时都会被解引用（Stroustrup [1997]，第98页）。例如，在前面的代码中，s += 1与r += 1相同（s首先被解引用），而p += 1递增p的指针值，因此p现在指向不同的位置（如果double占用8字节，则实际上高8字节）。

C++和C中另一个复杂的因素是，数组是指向其第一个组件的隐式常量指针。因此，我们可以在C或C++中编写如下代码：

```
int a[] = {1,2,3,4,5}; /* a[0] = 1, etc. */
int* p = a; /* p points to first component of a */
printf("%d\n", *p); /* prints value of a[0], so 1 */
printf("%d\n", *(p+2)); /* prints value of a[2]= 3 */
printf("%d\n", *(a+2)); /* also prints 3 */
printf("%d\n", 2[a]); /* also prints 3! */
```

实际上，C中的a[2]只是a + 2的简写表示法，并且，根据加法交换律，我们可以等价地写成2[a]！

指针在创建递归类型时最有用：递归类型是在其声明中使用自身的类型。递归类型在数据结构和算法中非常重要，因为它们自然对应递归算法，并表示其大小和结构事先未知，但可能随计算进行而变化的数据。两个典型示例是列表和二叉树。考虑字符列表的以下类C声明：

```
struct CharList{
char data;
struct CharList next; /* not legal C! */
};
```

原则上，没有理由这样的递归定义是非法的；递归函数具有类似的结构。但是，仔细查看此声明会发现一个问题：任何此类数据都必须包含无限数量的字符。与递归函数的类比中，这就像一个没有“基础情况”（即停止递归的测试）的递归函数：

```
int factorial (int n){
return n * factorial (n - 1); /* oops */
}
```

该函数缺少对小n的测试，导致无限次调用factorial（至少直到内存耗尽）。我们可以尝试通过使用一个union提供基础情况来在CharList的定义中消除此问题：

```
union CharList{
enum { nothing } emptyCharList; /* no data */
struct{
char data;
union CharList next; /* still illegal */
} charListNode;
};
```

当然，这仍然是“一厢情愿”，因为在标注的行中，代码仍然是非法的C。但是，如果将此数据类型视为CharList作为集合的抽象定义，那么它实际上是有意义的，从而给出了CharList的以下递归方程：

```
CharList = {nothing} < char × CharList
```

其中<是并集，×是笛卡尔积。在6.2.1节中，我们描述了如何将BNF规则解释为递归集合方程，这些方程通过取最小解（或最小固定点）来定义集合。当前情况完全类似，可以证明前面方程的最小固定点解是：

```
{nothing} < char < (char × char) < (char × char × char) < ...
```

也就是说，列表要么是空列表，要么是包含一个字符的列表，要么是包含两个字符的列表，依此类推；参见练习8.7。确实，ML允许将CharList的定义写成与上述非法C几乎相同的形式：

```
datatype CharList = EmptyCharList | CharListNode of char * CharList ;
```

为什么这在C中仍然是非法的？答案在于C的数据分配策略，它要求每种数据类型在翻译时都有确定的固定最大尺寸。不幸的是，CharList类型的变量没有固定大小，无法在执行前分配。这是在没有完全动态运行时环境的语言中定义此类数据类型的一个不可逾越的障碍；请参见第10章。大多数命令式语言采用的解决方案是使用指针来允许手动动态分配。因此，在C中，类型声明中直接使用递归是被禁止的，但通过指针进行间接递归声明是允许的，如以下（现在合法的）C声明所示：

```
struct CharListNode{
    char data;
    struct CharListNode* next; /* now legal */
};
typedef struct CharListNode* CharList;
```

有了这些声明，CharListNode中的每个单独元素现在都有固定大小，并且可以将它们串联起来形成任意大小的列表。请注意，不再需要union，因为我们使用空指针（C中的特殊地址0）来表示空列表。非空CharList是使用手动分配构建的。例如，包含单个字符‘a’的列表可以按如下方式构建：

