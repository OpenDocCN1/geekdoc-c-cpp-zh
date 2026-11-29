
lvalue表达式所表示的左值所引用的最派生对象（1.8）的类型。[示例：如果指针（8.3.1）p的静态类型为“指向类B的指针”，且正指向从B派生的类D（第10条）的对象，则表达式*p的动态类型为“D”。引用（8.3.2）处理方式类似。] 左值表达式的动态类型是其静态类型。

对象的动态类型和静态类型之间的差异仅在C++中有意义。

使用有效类型意味着C为某些在C++中没有类型的对象赋予类型。C++要求类型相同，而C只要求类型兼容。然而，唯一的差异发生在枚举类型及其兼容的整数类型混合使用时。

## Coding Guidelines

具有兼容类型的两个对象可能使用了一个或多个typedef名称声明，这些名称可能依赖于条件预处理指令。确保此类类型保持兼容是一项软件工程问题，超出了这些编码指南的范围。

使用枚举类型以及实现选择兼容整数类型的问题在其他地方讨论。

## Example

```
extern int f(int);

void DR_053(void)
{
int (*fpl)(int) = f;
int (*+fpl)() = &fpl;


/* In the following call the value of fpl is being accessed by an
 * lvalue that is different from its declared type, but is compatible
 * with its effective type: (int (*)()) vs. (int (*)(int)).
 *
(*+fpl)(3);
}
```

— 与对象的有效类型兼容的类型的限定版本，

## Commentary

限定不会改变类型（或其指针）的表示或对齐方式，只改变翻译时语义。向用于访问对象值的类型添加限定符不会改变该值。

volatile限定符仅表示对象的值可能以翻译器未知的方式发生变化（因此生成的机器码质量可能会下降，因为翻译器无法利用先前的访问来优化当前访问）。

## Other Languages

包含与C const限定符（即只读限定符）执行类似功能的限定符的语言，通常允许具有该类型的对象访问同一类型但未限定的其他对象。

## Example

```
extern int glob;

void f(const int *p_i)
{
/*
 * Only ever read the value pointed to by p_i, but may
 * directly, or indirectly, cause glob to be modified.
 */
void g(void)
{
    const int max = 33;
    f(max);
    f((const int *)&glob);
}
```

## 963 — 与对象的有效类型对应的有符号或无符号类型，

### Commentary

同一类型的有符号/无符号版本被指定为具有相同的表示和对齐要求，以支持这种访问。标准在此不限制被访问的存储值所表示的值。此列表的意图是指定可能的别名情况，而非可能的行为。

### Other Languages

很少有语言支持无符号类型。支持此类类型的语言不要求实现支持C中可用形式的有符号和无符号类型之间的相互访问。

### Coding Guidelines

有符号整数类型的非负值范围必须是相应无符号整数类型的子范围。然而，不能假设这种明确允许使用有效类型的有符号或无符号版本访问对象意味着行为总是定义良好的。关于使用表示信息的指南建议在此适用。

如果需要将参数传递给接受相反有符号类型指针的函数，则需要显式转换。此类转换涉及的问题在其他地方讨论。

## 964 — 与对象有效类型的限定版本对应的有符号或无符号类型，

### Commentary

这是前两种情况的组合。

## 965 — 聚合或联合类型，其成员中包含上述类型之一（包括递归地，子聚合或包含的联合的成员），或

### Commentary

特定对象可能是数组的元素或结构或联合类型的成员。具有这些派生类型之一的对象可以作为整体访问；例如，使用赋值运算符（数组对象需要是结构或联合类型的成员）。正是这种作为整体的访问反过来访问了成员的存储值。

### Common Implementations

大量研究已投入到分析循环内数组索引模式，以便并行化该循环的执行。但是，对于循环外的数组对象，投入到跟踪特定数组元素内容的研究工作相对较少。少数研究翻译器在执行流分析时会将结构和联合对象分解为其组成成员。这使得对别名信息的分析粒度更细。

## Example

```
1 #include <string.h>
2
3 extern long *p1;
4
5 union U {
6   int i;
7   long l;
8   } u1;
9 struct S {
10   int i;
11   long l;
12   } sil1, sil2;
13
14 long a1[3];
15
16 void f(void)
17 {
18   *p1 = 33;
19
20   /*
21   * The following four statements may all cause the value
22   * pointed to by p1 to be modified.
23   */
24   memset(&u1, 0, sizeof(u1));
25   memset(&sil1, 0, sizeof(sil1));
26   memset(&a1, 0, sizeof(a1));
27   sil2 = sil1;
28
29   if (*p1 == 33) /* This test is not guaranteed to be true. */
30     a1[0] = 9;
31 }
```

- — 字符类型。

## Commentary

在void类型发明之前（在C的早期演化过程中[1199]），指向字符类型的指针被用作将具有不同指针类型的值作为参数传递给函数调用的通用方法。

虽然库函数始终可用于将任意数量的字节从一个对象复制到另一个对象（例如，memcpy），但许多开发者更倾向于执行内联复制（在复制点编写循环）或调用自己的函数。这些偏好没有消失的迹象，标准需要继续支持具有字符类型的对象可以作为其他类型对象的别名的可能性。

## C++

- — char或unsigned char类型。

C++标准没有明确指定对字符类型signed char的支持。但是，它确实指定类型char可能具有与signed char（或unsigned char）相同的表示和值范围。

使用char或unsigned char类型访问对象的子组件是常见做法。

然而，存在使用`signed char`的代码，任何实现不假设具有类型`signed char`的对象不是访问任何对象的合法别名的供应商都将是勇敢的。

## Other Languages

虽然其他语言可能不赞成访问对象的子组件，但它们的实现有时会提供在字节级别进行此类访问的机制。

## Coding Guidelines

使用具有字符类型的lvalue表达式访问不具有字符类型的对象，即使用表示信息，这由一项指南建议涵盖。类型`unsigned char`的特殊情况在其他地方讨论。

## 967 浮点表达式可能被 _收缩_，即被视为原子操作进行求值，从而省略源代码和表达式求值方法所暗示的舍入错误。75

### Commentary

这定义了术语 _收缩_。

某些处理器具有在交付结果之前执行多个C操作的指令。此类多操作指令最常见的实例是浮点乘/加对，接受三个操作数并交付求值 `x + y * z` 的结果。这种所谓的 _融合_ 乘/加指令反映了数值计算中常见的操作类型——例如，矩阵乘法和FFT计算。融合指令可能比等效的两条指令执行得更快，并可能返回更高精度的结果（因为中间结果没有进行转换或舍入）。

标准中的此措辞明确指出，C标准允许使用此类融合指令（受`FP_CONTRACT` pragma的使用约束），即使这意味着表达式的最终结果与使用几条独立指令时的结果不同。

### C90

此明确许可是C99中的新内容。

### C++

与C90一样，C++标准对此主题未作说明。

### Other Languages

在指定程序行为时，很少有语言涉及指令级处理器细节。Fortran没有明确提到收缩，但某些实现会使用它。

### Common Implementations

某些实现在其C90实现中使用了融合乘/加指令。

### Coding Guidelines

由实现收缩的表达式可能被认为具有执行更快和精度更高的双重优势。但是，在某些情况下，完整计算的精度可能会降低。与收缩表达式相关的问题在其他地方讨论。

## 968 `<math.h>` 中的 `FP_CONTRACT` pragma 提供了一种禁止收缩表达式的方法。

### Commentary

`FP_CONTRACT` pragma 还提供了一种在实现支持的情况下允许收缩表达式的方法。

### C90

对 `FP_CONTRACT` pragma 的支持是C99中的新内容。
