
为 loc_2 和 loc_3 分配的存储可能会重叠。之所以可能，是因为包含它们定义的块互不嵌套，且它们的生命周期不重叠。进入 f 时，开发者定义的自动对象所需的总存储量（假设 sizeof(long) <= sizeof(double)）为 sizeof(int) * padding_for_double_alignment + sizeof(double)。

## Coding Guidelines

当存储有限时，在包含对其访问的最近周围块中定义对象，可以减少最大存储需求（因为定义了生命周期不重叠的对象可以共享存储空间）。让翻译器执行处理此类共享存储所需的管家工作，比手动尝试（通过为不重叠目的使用相同对象）更安全。关于对象被用于何种用途的问题在其他地方讨论过。如果标识符仅在嵌套块中被引用，决定应在哪个块中定义它的问题也在其他地方讨论过。

## Example

```
1  int glob;
2  int *pi = &glob;
3  
4  void f(void)
5  {  /* Lifetime of loc starts here. */
6  
7  block_start:
8  
9  *pi++;  /* The identifier loc is not visible here. */
10 
11  if (*pi == 1)
12     goto skip_definition;  /* Otherwise we always execute initializer. */
13 
14  int loc = 1;
15 
16  skip_definition:
17 
18  pi=&loc;
19 
20  if (loc != 7)
21     goto block_start;
22 
23  /* Lifetime of loc ends here. */ }
```

（进入封闭块或调用函数会挂起，但不会结束，当前块的执行。）

## Commentary

当块内的控制流将执行转移到同一或较低块嵌套级别的块，或导致包含它的函数执行终止时，块的执行结束（即，通过执行 **return** 语句，或调用 **longjmp**、**exit** 或 **abort** 函数之一）。

C 被称为 *块结构* 语言。

## C++

此类对象在块执行期间以及块被挂起期间（通过函数调用或信号接收）存在并保留其最后存储的值。

> 这些对象的存储一直持续到创建它们的块退出。

## Other Languages

此行为在块结构语言中很常见。

## Coding Guidelines

假定定义了 `volatile` 限定符的对象仅在定义它们的块执行期间才能由实现修改是不正确的。此类对象可以在其生命周期的任何点被修改。

> 如果以递归方式进入块，则每次都会创建该对象的新实例。

## Commentary

这只能通过对包含该块的函数进行递归调用来发生。使用 `goto` 语句跳回块的开头，不是对该块的递归调用。

## C90

C90 标准未指出此事实。

## C++

> 允许递归调用，但调用名为 main 的函数除外 (3.6.1)。

> 具有自动存储期 (3.7.2) 的变量在每次执行其声明语句时都会被初始化。在块中声明的具有自动存储期的变量在退出块时被销毁 (6.6)。

*如果未为对象指定初始化器，且该对象为（可能带 cv 限定的）非 POD 类类型（或其数组），则该对象应被默认初始化；如果该对象为 const 限定类型，则底层类类型应具有用户声明的默认构造函数。*
*否则，如果未为对象指定初始化器，则该对象及其子对象（如果有）具有不确定的初始值* *³⁹⁰* *：如果该对象或其任何子对象为 const 限定类型，则程序不正确。*

C 没有构造函数。因此，带有结构或联合类型的 const 限定对象定义在 C++ 中将是不正确的。

```
1   struct T {int i;};
2
3   void f(void)
4   {
5   const struct T loc; /* very suspicious, but conforming */
                   // ill-formed
6   }
```

## Other Languages

此行为在几乎所有块作用域语言中都很常见。某些语言（例如 awk）为所有对象提供初始值（通常为零或空格字符）。

## Common Implementations

某些实现会在创建时为自动存储和分配的存储赋零值。他们这样做是为了增加包含对未初始化对象访问的程序按预期工作的可能性。他们通过帮助防止源代码中的错误，表现得 *对应用程序用户友好*。（许多对象由开发者最初设置为零，而这种隐式实现值赋值模拟了代码作者可能意图的行为。）

某些实现（例如 Diab Data 编译器¹³⁵⁹）支持 *-Xinit-1-locals-mask* 选项，会隐式地将某个大值或陷阱表示赋给新分配的存储。其意图是通过帮助尽快检测由使用未初始化对象造成的故障，来表现得对 *开发者友好*。赋予不寻常的值可能会导致从未初始化对象读取产生意外效果并被快速检测到。Burroughs B6700（Unisys A 系列的前身）¹¹⁴²⁶¹ 将其 48 位字初始化为 0xbadbadbada。值 0xdeadbeef 在 IBM 支持的多个环境中被使用。

## Coding Guidelines

令人惊讶的是，未初始化对象经常包含导致程序执行产生合理结果的值。让实现隐式地将对象初始化为某个 *友好* 值，有助于更快地追查此类故障，并有助于防止合理结果掩盖源代码中的潜在问题。

462 如果为对象指定了初始化，则在块执行过程中每次到达声明时都会执行：

## Commentary

操作序列在 C 标准的其他地方有更详细的规定。

如果控制流跳过声明（例如通过使用 *goto* 语句），则不会执行初始化；但是，对象的生命周期不受影响（存储在进入块时已经分配）。

由于初始化是在程序执行期间进行的，因此计算浮点常数可能会引发异常。即使浮点常数看起来与其被赋值的对象具有相同的类型，也可能发生这种情况。实现可以自由地在更宽的格式中计算初始化表达式，然后需要将其转换为对象类型。正是从任何更宽格式转换为对象类型的转换可能会引发异常。

```
#include <math.h>

void f(void)
{
 static float w = 1.1e75; /* Performed at translation time, no exception raised. */
 /*
 * The following may all require conversions at execution time.
 * Therefore they can all raise exceptions.
 */
 float x_1 = 1.1e75;
 double x_2 = 1.1e75;
 float x_3 = 1.1e75f;

 /*
 * The following do not require any narrowing conversions and cannot raise exceptions.
 */
 long double x_4 = 1.1e75;
 double_t x_5 = 1.1e75;

 /*
 * For constant expressions we have (the final value of y and z is undefined)...
 */
 static double y = 0.0/0.0; /* Performed at translation time, no exception raised. */
 auto double z = 0.0/0.0; /* Performed at execution time, may raise exception. */
}
```

## C90

> *如果为对象中存储的值指定了初始化，则在每次正常进入时执行，但如果块是通过跳转到标记语句而进入的，则不执行。*

支持混合语句和声明是 C99 中的新功能。措辞的变化旨在确保现有 C90 程序的语义不受此增强功能的影响。

## Other Languages

某些语言不允许对象定义包含初始化器。那些允许的语言通常遵循与 C 相同的初始化规则。

## Common Implementations

对于具有标量类型的对象，为初始化器生成的机器代码可能看起来与为赋值语句生成的代码相同。对于派生类型，实现拥有生成更高质量代码所需的所有信息。例如，对于数组类型，所有元素都为零值的情况通常是一种特殊情况，并会生成机器代码循环来处理它。

## Example

```
void f(int x)
{
 switch(x)
 {
 int i=33; /* This initialization never occurs. */
 
 case 1: x--;
```
