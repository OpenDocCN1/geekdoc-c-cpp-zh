

## Coding Guidelines

开发者不太可能在本意是 (int)1 时编写诸如 (int){1} 这样的表达式（在标准的美国 PC 兼容键盘上，字符对 { / 和 } 分别出现在四个不同的键上）。这种用法可能通过使用参数化宏出现。然而，在撰写本文时，对这种新语言结构的使用经验尚不足以知道是否有必要提出任何指南建议。

## Example

以下都会给 loc 赋值。前两个赋值涉及从左值到值的转换。在接下来的两个赋值中，被赋值的操作数已经是一个值。

```
extern int glob = 1;

void f(void)
{
    int loc;

    loc=glob;
    loc=(int){1};

    loc=2;
    loc=(int)2;
}
```

1063 例如，强制类型转换仅指定转换为标量类型或 void，且强制类型转换表达式的结果不是左值。

## Commentary

这些是对此类表达式的类型和操作数的限制，以及其结果的一个属性。

## Example

```
&(int)x; /* Constraint violation. */
&(int)(x); /* Address of an unnamed object containing the current value of x. */
```

1064 复合字面量的值是由初始化器列表初始化的无名对象的值。

## Commentary

复合字面量表现得好像初始化器列表就是其值，与无名对象（由初始化器列表中的值初始化）作为其值之间的区别，只有在对其应用取地址运算符时才会显现。创建无名对象并不意味着局部分配的存储是这一区别的一个因素。在将复合字面量定义为字面量的语言的实现中，有时会使用局部分配的临时存储来保存其值。C 实现可能会发现可以优化掉任何实际无名存储的分配。

## Common Implementations

如果复合字面量出现在需要其值的上下文中（例如，赋值），实现有明显的机会直接使用初始化器列表的值。C99 仍然太新，尚不清楚大多数实现是否会利用此优化。

## Coding Guidelines

将复合字面量的值视为无名对象，还是视为初始化器列表的值，这种区别可能被视为一种不必要的复杂化，不值得向开发者讲解。在获得更多关于开发者使用复合字面量时会犯哪些错误的经验之前，无法推荐任何指南。

## Example

```
#include <string.h>

struct TAG {
    int mem_1;
    float mem_2;
};

struct TAG o_sl = (struct TAG){1, 2.3};

void f(void)
{
    memcpy(&o_sl, &(struct TAG){4, 5.6}, sizeof(struct TAG));
}
```

如果复合字面量出现在函数体之外，则该对象具有静态存储持续时间；

## Commentary

此规范与函数体之外的其他对象声明的行为一致。复合字面量的存储持续时间基于其出现的上下文，而不取决于其初始化器列表是否由常量表达式组成。

```
struct s_r {
    int mem;
};

static struct s_r glob =
{4};
static struct s_r col = (struct s_r){4}; /* Constraint violation. */
static struct s_r *p_g = &(struct s_r){4};

void f(void)
{
    static struct s_r loc =
    {4};
    static struct s_r col = (struct s_r){4}; /* Constraint violation. */
    static struct s_r *p_l = &(struct s_r){4}; /* Constraint violation. */
}
```

## Other Languages

其他支持某种形式复合字面量的语言所规定的存储持续时间各不相同。有些允许开发者选择（例如，Algol 68），有些要求它们动态分配（例如，Ada），而在其他一些语言中（例如，Fortran 和 Pascal），这个问题无关紧要，因为无法获取它们的地址。

否则，它具有与包围块相关联的自动存储持续时间。

## Commentary

可以在包含初始化器的对象定义与复合字面量（即无名对象的定义）之间划出类比。相关对象的生存期开始于进入包含其定义的块时。然而，在程序执行过程中遇到声明之前，这些对象不会被赋予其初始值（如果有的话）。

与复合字面量关联的无名对象，在程序执行过程中每次遇到包含它的语句时都会被初始化。之前的调用（可能已修改无名对象的值）或递归调用中的嵌套调用，都不会影响新创建对象的值。无名对象的存储在进入块时创建。执行包含复合字面量的语句不会导致分配任何新存储。对包含复合字面量的函数进行递归调用，会为每个嵌套调用分配不同的存储，用于无名对象。

```
struct foo {
    struct foo *next;
    int i;
};
void WC14_N759(void)
{
    struct foo *p,
        *q;
/* ... */
    p = NULL;
    for (int j = 0; j < 10; j++)
    {
        q = &((struct foo){ .next = p, .i = j });
        p = q;
    }

/* ... is equivalent to the loop below. */

    ...
    p = NULL;
    for (int j = 0; j < 10; j++)
    {
        struct foo T;
        T.next = p;
        T.i = j;
        q = &T;
        p = q;
    }
}
```

## Common Implementations

尝试优化由常量表达式列表组成的复合字面量，在多大程度上是值得的？例如，通过检测那些从未被修改的字面量，或者将它们放置在可以从中复制或指向的静态存储区域？关于这些以及许多其他与复合字面量相关的优化问题的答案，将不得不等到翻译器厂商了解其客户如何使用这种对 C 来说是新的结构。

## Coding Guidelines

可以在与复合字面量关联的无名对象与 C++ 中创建的临时对象之间划出类比。经验表明，C++ 开发者有时会假设临时对象的生存期大于该语言标准所要求的生存期。基于此经验，可以预期使用 C 的开发者可能会在与复合字面量关联的无名对象的生存期上犯类似的错误。只有时间才能证明这些错误是否足够普遍或严重，以至于对复合字面量应用取地址运算符（用于扩展可以访问无名对象的语句范围所需的运算符）的好处，会被故障的可能成本所抵消。

此处适用的指南建议是关于将对象的地址赋给生存期大于被寻址对象的指针对象。

```
#include <stdint.h>
extern int glob;
struct s_R {
    int mem;
};
void f(void)
{
    struct s_R *p_s_r;
    if (glob == 0) {
        p_s_r = &((struct s_R){1});
    }
    else
    {
        p_s_r = &((struct s_R){2});
    }
    /* The value of p_s_r is indeterminate here. */
    /* The iteration-statements all enclose their associated bodies in
       a block. The effect of this block is to start and terminate
       the lifetime of the contained compound literal.
    */
    p_s_r=NULL;
    while (glob < 10)
    {
        /*
        * In the following test the value of p_s_r is indeterminate
        * on the second and subsequent iterations of the loop.
        */
        if (p_s_r == NULL)
            p_s_r = &((struct s_R){1});
    }
}
```

6.7.8 中关于初始化器列表的所有语义规则和约束均适用于复合字面量。82)

## Commentary

它们相同，除了

- 初始化器列表不会创建对象，它们只是用于初始化对象的一组值；以及
- 类型是从被初始化的对象推断出来的，而不是从类型名称推断出来的。

## Coding Guidelines

为初始化器讨论的许多编码指南问题也适用于复合字面量。

字符串字面量和带有 const 限定类型的复合字面量，不必指定不同的对象。83)

