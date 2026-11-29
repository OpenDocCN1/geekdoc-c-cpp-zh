

## Example

```
1  void f(void)
2  {
3  int X;
4  int Y;
5
6  {
7  int X; /* A different object named X. */
8  int Z;
9
10 } /* Scope of X and Z ended at the } */
11 } /* Scope of X and Y ended at the } */
12
13 void g(void)
14 {
15 for (int index = 0; index < 10; index++)
16 {
17 int index;
18 /* Scope of second index ends here. */
19 /* Scope of first one ends here. */
```

416

Structure, union, and enumeration tags have scope that begins just after the appearance of the tag in a type specifier that declares the tag.

结构、联合和枚举标记的作用域从在声明该标记的类型说明符中出现标记后立即开始。

tag scope begins

标记作用域开始

### Commentary

The scope of some identifiers does not start until their declarator is complete. Applying such a rule to tags would prevent self-referencing structure and union types (i.e., from having members that pointed at the type currently being defined).

某些标识符的作用域要等到其声明符完成后才开始。如果将此规则应用于标记，将阻止自引用结构和联合类型（即，拥有指向当前正在定义的类型的成员）。

441 identifier scope begins

441 标识符作用域开始

```
1  struct S1_TAG {
2      struct S1_TAG *next;
3  };
```

However, just because a tag is in scope and visible does not mean it can be referenced in all of the contexts that a tag can appear in. A tag name may be visible, but denoting what is known as an incomplete type.

但是，仅仅因为一个标记在作用域内且可见，并不意味着它可以在标记可以出现的所有上下文中被引用。标记名称可能可见，但表示所谓的不完整类型。

558 incomplete type completed by

558 由不完整类型完成

```
1  struct S2_TAG {
2      char mem1[sizeof(struct S2_TAG)]; /* Constraint violation. */
3  };
4
5  /*
6   * Here E_TAG becomes visible once the opening { is reached,
7   * However, the decision on the size of the integer type chosen may
8   * require information on all of the enumeration constant values and
9   * its type is incomplete until the closing }.
10  */
11 enum E_TAG { E1 = sizeof(enum E_TAG) };
```

### C++

The C++ Standard defines the term point of declaration (3.3.1p1). The C++ point of declaration of the identifier that C refers to as a tag is the same (3.3.1p5). The scope of this identifier starts at the same place in C and C++ (3.3.2p1, 3.3.5p3).

C++ 标准定义了“声明点”术语（3.3.1p1）。C++ 中 C 称为标记的标识符的声明点相同（3.3.1p5）。该标识符的作用域在 C 和 C++ 中从同一位置开始（3.3.2p1, 3.3.5p3）。

### Coding Guidelines

The scope of a tag is important because of how it relates to completing a previous incomplete structure or union type declaration. This issue is discussed in more detail elsewhere.

标记的作用域很重要，因为它与完成先前不完整的结构或联合类型声明有关。此问题在其他地方有更详细的讨论。

558 incomplete type completed by

558 由不完整类型完成

## 6.2.1 Scopes of identifiers

- 1.

Each enumeration constant has scope that begins just after the appearance of its defining enumerator in an enumerator list.

每个枚举常量的作用域从其定义枚举量在枚举量列表中出现后立即开始。

### Commentary

The definition of an enumerator constant can include a constant expression that specifies its value. The scope of the enumeration constant begins when the following comma or closing brace is encountered. This enables subsequent enumerators to refer to ones previously defined in the same enumerated type definition.

枚举常量的定义可以包含指定其值的常量表达式。枚举常量的作用域在遇到以下逗号或右花括号时开始。这使得后续枚举量可以引用同一枚举类型定义中先前定义的枚举量。

### C++

> > 3.3.1p3
> > The *point of declaration* for an enumerator is *immediately after its* enumerator-definition. [Example:]
> > `const int x = 12;`
> > `{ enum { x = x }; }`
> > Here, the *enumerator* x is initialized with the value of the constant x, namely 12. ]

> > 3.3.1p3
> > 枚举量的 *声明点* 在其 *枚举量定义之后立即*。[示例:]
> > `const int x = 12;`
> > `{ enum { x = x }; }`
> > 这里，枚举量 x 用常量 x 的值（即 12）进行初始化。 ]

In C, the first declaration of x is not a constant expression. Replacing it by a definition of an enumeration of the same name would have an equivalent, conforming effect in C.

在 C 中，x 的第一个声明不是常量表达式。用同名枚举的定义替换它，在 C 中将产生等效且符合标准的效果。

### Coding Guidelines

The example below illustrates an extreme case of the confusion that can result from reusing identifier names. The guideline recommendation dealing with reusing identifier names is applicable here.

下面的示例说明了重用标识符名称可能导致的混乱的极端情况。关于重用标识符名称的指南建议适用于此情况。

### Example

```
1  enum {E = 99};

2

3  void f(void)
4  {
5    enum { E = E + 1  /* Original E still in scope here. */
6           , /* After comma, new E in scope here, with value 100. */
7          F = E};     /* Value 100 assigned to F. */
8  }
```

- 1.

Any other identifier has scope that begins just after the completion of its declarator.

任何其他标识符的作用域从其声明符完成后立即开始。

### Commentary

The other identifiers are objects, typedefs, and functions. For objects’ definitions, the declarator does not include any initializer that may be present. A declarator may begin the scope of an identifier, but subsequent declarators in the same scope for the same identifier may also appear (and sometimes be necessary) in some cases.

其他标识符是对象、typedef 和函数。对于对象的定义，声明符不包括可能存在的任何初始化器。声明符可以开始标识符的作用域，但在某些情况下，同一作用域中同一标识符的后续声明符也可能出现（有时也是必要的）。

### C++

The C++ Standard defines the potential scope of an identifier having either local (3.3.2p1) or global (3.3.5p3) scope to begin at its *point of declaration* (3.3.1p1). However, there is no such specification for identifiers having function prototype scope (which means that in the following declaration the second occurrence of p1 might not be considered to be in scope).

C++ 标准将具有局部（3.3.2p1）或全局（3.3.5p3）作用域的标识符的潜在作用域定义为从其 *声明点*（3.3.1p1）开始。但是，对于具有函数原型作用域的标识符没有这样的规范（这意味着在以下声明中，第二次出现的 p1 可能不被视为在作用域内）。

```
void f(int p1, int p2(sizeof(p1)));
```

No difference is flagged here because it is not thought likely that C++ implementation will behave different from C implementations in this case.

此处未标记差异，因为不太可能 C++ 实现在此情况下与 C 实现表现不同。

### Other Languages

Some languages define the scope of an identifier to start at the beginning of the block containing its declaration. This design choice can make it difficult for a translator to operate in a single pass. An identifier from an outer scope may be referenced in the declaration of an object; a subsequent declaration in the same block of an identifier with the same name as the referenced outer scope one invalidates the reference to the previous object declaration and requiring the language translator to change the associated reference.

某些语言将标识符的作用域定义为从包含其声明的块的开头开始。这种设计选择可能使翻译器难以在单遍中运行。外部作用域的标识符可能在对象的声明中被引用；同一块中同名标识符的后续声明会使对先前对象声明的引用失效，并要求语言翻译器更改关联的引用。

420 block scope terminates

420 块作用域终止

In some cases the scope of an identifier in Java can extend to before its point of declaration.

在某些情况下，Java 中标识符的作用域可以扩展到其声明点之前。

### Coding Guidelines

Cases such as the one given in the next example, where two entities share the same name and are visible in different portions of the same block are covered by the guideline recommendation dealing with reusing identifier names.

如下一个示例所示，两个实体共享同一名称并在同一块的不同部分可见的情况，由关于重用标识符名称的指南建议涵盖。

792.1 identifier denoting same

792.1 表示相同的标识符

### Example

```c
1    void f(void)
2    {
3        enum {c, b, a};
4        typedef int I;
5
6        {
7            I I; /*
8                 * The identifier object does not become visible until the ;
9                 * is reached, by which time the typedef has done its job.
10                */

11           int a[4]; /*
12                     * Declarator completed after the closing }, number of
13                     * elements refers to the enumeration constant a.
14                     */

15           struct T {struct T *m;} x = /* declarator complete here. */
16                                         {&x};
17       }
18   }
```

419 **Forward references:** declarations (6.7), function calls (6.5.2.2), function definitions (6.9.1), identifiers (6.4.2), name spaces of identifiers (6.2.3), macro replacement (6.10.3), source file inclusion (6.10.2), statements (6.8).

419 **前向引用：** 声明（6.7），函数调用（6.5.2.2），函数定义（6.9.1），标识符（6.4.2），标识符的名称空间（6.2.3），宏替换（6.10.3），源文件包含（6.10.2），语句（6.8）。

## 6.2.2 Linkages of identifiers

420 An identifier declared in different scopes or in the same scope more than once can be made to refer to the same object or function by a process called *linkage*.<sup>21)</sup>

420 在不同作用域中声明或在同一作用域中多次声明的标识符，可以通过称为 *链接* 的过程来引用同一对象或函数。<sup>21)</sup>

linkage

链接

### Commentary

This defines the term *linkage*. It was introduced into C90 by the Committee as a means of specifying a model of separate compilation for C programs.

这定义了 *链接* 术语。它由委员会引入 C90，作为指定 C 程序分离编译模型的一种手段。

It is intended that the different scopes mentioned apply to file scopes in both the same and different translation units (block scopes can also be involved in the case of tags). The need to handle multiple declarations, in the same and different translation units, of the same file scope objects was made necessary by the large body of existing source code that contained such declarations. Linkage is the mechanism that makes it possible to translate different parts of a program at different times, each referring to objects and functions defined elsewhere.

旨在提到的不同作用域适用于相同和不同翻译单元中的文件作用域（在标记的情况下，块作用域也可能涉及）。处理相同和不同翻译单元中相同文件作用域对象的多个声明的需求，是由大量包含此类声明的现有源代码所决定的。链接是使在不同时间翻译程序的不同部分成为可能的机制，每个部分都引用在其他地方定义的对象和函数。

117 program not translated at same time

117 程序未同时翻译

The definition model to be used for objects with external linkage was a major C89 standardization issue. The basic problem was to decide which declarations of an object define storage for the object, and which merely reference an existing object. A related problem was whether multiple definitions of storage are allowed, or only one is acceptable. Pre-C89 implementations exhibit at least four different models, listed here in order of increasing restrictiveness:

用于具有外部链接的对象的定义模型是 C89 标准化的一个主要问题。基本问题是决定哪些对象声明为对象定义存储，哪些仅引用现有对象。一个相关问题是是否允许多个存储定义，或者只能有一个。C89 之前的实现至少表现出四种不同的模型，此处按限制性递增顺序列出：

- Common Every object declaration with external linkage, regardless of whether the keyword extern appears in the declaration, creates a definition of storage. When all of the modules are combined together, each definition with the same name is located at the same address in memory. (The name is derived from common storage in Fortran.) This model was the intent of the original designer of C, Dennis Ritchie.

- Common 无论声明中是否出现关键字 extern，每个具有外部链接的对象声明都会创建存储定义。当所有模块组合在一起时，每个同名定义都位于内存中的同一地址。（该名称源自 Fortran 中的公共存储。）此模型是 C 的原始设计者 Dennis Ritchie 的意图。

- Relaxed Ref/Def The appearance of the keyword extern in a declaration, regardless of whether it is used inside or outside of the scope of a function, indicates a pure reference (ref), which does not define storage. Somewhere in all of the translation units, at least one definition (def) of the object must exist. An external definition is indicated by an object declaration in file scope containing no storage class modifier. A reference without a corresponding definition is an error. Some implementations also will not generate a reference for items which are declared with the extern keyword but are never used in the code. The UNIX operating system C compiler and linker implement this model, which is recognized as a common extension to the C language (see §K.5.11). UNIX C programs which take advantage of this model are standard conforming in their environment, but are not maximally portable (not strictly conforming).

- Relaxed Ref/Def 声明中出现关键字 extern，无论它是否在函数作用域内或外部使用，都表示纯引用（ref），不定义存储。在所有翻译单元中，对象必须至少存在一个定义（def）。外部定义由文件作用域中不包含存储类修饰符的对象声明指示。没有相应定义的引用是错误。某些实现还不会为使用 extern 关键字声明但在代码中从未使用的项目生成引用。UNIX 操作系统 C 编译器和链接器实现此模型，该模型被视为 C 语言的常见扩展（参见 §K.5.11）。利用此模型的 UNIX C 程序在其环境中符合标准，但不可最大程度移植（不严格符合标准）。

- Strict Ref/Def This is the same as the relaxed ref/def model, save that only one definition is allowed. Again, some implementations may decide not to put out references to items that are not used. This is the model specified in K&R.

- Strict Ref/Def 这与宽松 ref/def 模型相同，只是只允许一个定义。同样，某些实现可能决定不为未使用的项目输出引用。这是 K&R 指定的模型。

- Initialization This model requires an explicit initialization to define storage. All other declarations are references.

- Initialization 此模型要求显式初始化来定义存储。所有其他声明都是引用。

**Table 420.1:** Comparison of identifier linkage models

**表 420.1：** 标识符链接模型比较

| 模型 | 文件 1 | 文件 2 |
| :--- | :--- | :--- |
| common | extern int I; int main() { I = 1; second(); } | extern int I; void second() { third( I ); } |
| Relaxed Ref/Def | int I; int main() { I = 1; second(); } | int I; void second() { third( I ); } |
| Strict Ref/Def | int I; int main() { I = 1; second(); } | extern int I; void second() { third( I ); } |
| Initializer | int I = 0; int main() { I = 1; second(); } | int I; void second() { third( I ); } |

### C++

The C++ Standard also defines the term *linkage*. However, it is much less relaxed about multiple declarations of the same identifier (3.3p4).
*A name is said to have linkage when it might denote the same object, reference, function, type, template, namespace or value as a name introduced by a declaration in another scope.*

C++ 标准也定义了 *链接* 术语。但是，它对同一标识符的多个声明宽松程度要低得多（3.3p4）。
*当一个名称可能表示由另一作用域中的声明引入的名称所表示的同一对象、引用、函数、类型、模板、命名空间或值时，该名称被认为具有链接。*

