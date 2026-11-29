

![](img/6ea6e31db55f4232776e312caa41a33e_419_0.png)

图 397.1：C 支持的所有可能种类的标识符可以具有的所有链接、作用域和名称空间的组合。M 指结构或联合类型的成员。宏名称有单独的名称空间，它们没有链接，但其作用域没有正式指定的名称。

## 编码指南

使用同一标识符表示不同实体的一些成本和收益包括：

- **成本：** 阅读源代码时开发者误解数量的增加。例如，同一标识符在一个源文件中定义为文件作用域、静态链接、对象，在另一个源文件中定义为文件作用域、外部链接、对象，可能会误导那些不了解同一名称两种用途的开发者，使其对其中一个对象的赋值做出错误假设。一个标识符与另一个标识符的混淆性是标识符命名的主要问题之一，并在其他地方讨论。
- **收益：** 通过一致地使用标识符名称表示同一组语义属性，提高读者的回忆性能。例如，在不同结构中使用同一标识符表示成员，可以表明它们都具有相同的用途（例如，x_cord 用于保存图形绘制程序中 x 轴上的位置）。

| 术语 | 页码 |
|------|------|
| 标识符 | 792 |
| 声明符 | |
| 标识符 | 792 |
| 语义 as | |
| 成员 | 792 |
| 命名约定 | |
| 标识符 | 792 |
| 对象 | 1356 |

与标识符拼写及其所起作用相关的成本/收益权衡所涉及的问题，已在其他地方讨论。

## 示例

```c
#define SAME(SAME) SAME /* Macro and macro parameter name spaces. */
/*
* Additional lack of clarity could be obtained by replacing
```

![](img/6ea6e31db55f4232776e312caa41a33e_420_0.png)

图 397.2：同一翻译单元中拼写相同的标识符的声明数量。基于本书基准程序的翻译形式。请注意，同一类型的成员可能会被计算多次（即，它们在声明它们的每个翻译单元中都会被计算），而在函数定义中声明的参数和对象可能只被计算一次。

```c
 * any of the following identifiers, say id, by SAME(id).
 */

typedef struct SAME {    /* Tag name space. */
    int SAME;            /* Unique name space of this structure definition. */
    SAME;                /* Ordinary identifier name space. */
};

SAME *(f(SAME SAME))(struct SAME SAME) /* Different scopes. */
{
    SAME(SAME);          /* A use (of the macro). */
    if (SAME.SAME == sizeof(SAME)) /* More uses. */
        goto SAME;       /* Label name space. */
    else
    {                    /* A new scope. */
        enum SAME {      /* Different name space. */
            SAME Loc = SAME; /* A use. */
        }                /* Label name space. */
    SAME:;               /* Label name space. */
}
```

### 398 枚举的成员称为枚举常量。

## 注释

这定义了枚举常量一词。

## C++

C++ 标准中没有这样的显式定义（7.2p1 接近），尽管使用了枚举常量一词。

## 其他语言

枚举常量一词适用于大多数包含枚举类型的语言。

## 编码指南

使用此术语很重要。有时开发者会使用枚举标识符或枚举值等术语。很容易将这些术语与其他类型的标识符或值混淆。

宏名称和宏参数不在此进一步考虑，因为在程序翻译的语义阶段之前，源文件中任何宏名称的出现都会被替换为构成其宏定义的预处理标记序列。

### 注释

宏名称与所有其他名称不同，因为它们存在于一个没有嵌套的单一作用域中。宏定义在翻译阶段 4 之后不再存在，预处理指令也是如此。所谓的语义阶段是翻译阶段 7。

### 常见实现

少数翻译器会将标记与其展开的宏（如果有）相关联，以帮助提供更有信息量的诊断消息。

### 编码指南

这些编码指南中的一些适用于开发者可见的源代码。在这种情况下，如果宏名称出现在可见源代码中，需要以其未展开的形式予以考虑。

作用域的概念暗示了一种在预处理期间并不真正存在的编码结构（使用条件包含不会创建新作用域）。预处理器将其输入视为一个无结构（预处理指令除外）的预处理标记序列，其中一些具有特殊含义。虽然可以使用 #define/#undef 对来模拟作用域，但这种用法在实践中并不常见。

对于标识符所指定的每个不同实体，该标识符仅在称为其作用域的程序文本区域内可见（即，可以使用）。

### 注释

这定义了可见和作用域这两个术语。这里的可见是指使用标准中定义的查找标识符（已先前声明）的机制而可见。在 C 中，作用域的概念基于标识符在翻译阶段 7 中出现的文本上下文——即所谓的词法作用域（有时称为静态作用域，与动态作用域相对，动态作用域基于对象在程序执行期间创建的时间）。在许多情况下，命名对象的作用域与其生命周期密切相关。

### C++

> > 3.3p1
> >
> > 一般来说，每个特定名称仅在称为其作用域的某个可能不连续的程序文本部分内有效。
> >
> > 3.3p4
> >
> > 局部 extern 声明（3.5）可以将名称引入声明出现的声明区域，并还可以将（可能不可见）名称引入封闭命名空间；这些限制适用于两个区域。
> >
> > 3.3.7p5
> >
> > 如果一个名称在作用域内且未被隐藏，则称其为可见。

### 其他语言

作用域的概念存在于大多数编程语言中。在 Cobol 和某些 Basic 方言中，所有变量都具有相同的作用域。使用动态作用域的语言包括 APL、Perl、Snobol 4 和 Lisp（Lisp 的后续版本使用静态作用域；静态作用域支持在 Perl 版本 5 中引入）。虽然动态作用域非常灵活，但运行时效率不高，因为在程序执行期间必须找到实际引用的对象；由于在翻译时未知，无法在程序执行前固定其地址。

```C
#include <stdlib.h>

int total = 0;

void f_1(void)
{
    /*
    * With dynamic scoping the current function call chain is important.
    * If f_1 is called via f_2 then the local definition of total in f_2
    * would be assigned to.  If f_1 was called directly from main, the
    * file scope declaration of total would be assigned to.
    */
    total=1;
}

void f_2(void)
{
    int total;

    f_1();
}

int main(void)
{
    if (rand() > 20)
        f_1();
    else
        f_2();

    return total;
}
```

在某些语言中，标识符的作用域可能与其可见的程序文本区域不同。例如，Pascal 规定标识符的作用域从包含其声明的块的开头开始，但仅从声明点开始可见。

```Pascal
int sum;

void pascal_scope_rules(void)
{
    /*
    * In Pascal the scope of the local declarations start here.  The scope of the
    * nested declaration of sum starts here and hides the file scope declaration.
    * But the nested declaration of sum does not become visible until after its
    * declaration.
    */
    int add_up = sum; /* In Pascal there is no identifier called sum visible here. */
    int sum = 3;
}
```

## 常见实现

实现曾经利用标识符仅在作用域内可见（因此需要在其符号表中）这一事实来减少内部存储需求；在处理包含其声明的作用域完成后，释放用于标识符符号表条目的存储。许多现代实现不受严格存储限制的驱动，可能出于优化或改进诊断消息的原因保留该信息。

某些实现 *导出* 发生在块作用域中的外部声明到文件作用域。例如：

