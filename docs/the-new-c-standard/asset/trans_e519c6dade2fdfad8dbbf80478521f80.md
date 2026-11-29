

## 编码指南

An implementation's choice of type will affect the amount of storage allocated to objects defined to have the enumerated type. The alignment of structure members having such types may also be affected. One reason why some developers do not use enumerated types is that they do not always have control over the amount of storage allocated. While this is a very minor consideration in most environments, in resource constrained environments it may be of greater importance.

实现所选择的类型将影响分配给定义为枚举类型的对象的存储量。具有此类类型的结构成员的对齐方式也可能受到影响。一些开发者不使用枚举类型的原因之一是，他们并不总能控制分配的存储量。虽然在大多数环境中这是一个非常次要的考虑因素，但在资源受限的环境中，它可能更为重要。

A definition of an enumeration type may not include (most don't) enumeration constants for each of the possible values that can be represented in the underlying value representation (invariably some integer type). The guideline recommendation that both operands of a binary operator have the same enumerated type limits, but does not prevent, the possibility that a value not represented in the list of enumeration constants will be created.

枚举类型的定义可能不包含（大多数不包含）每个可能值的枚举常量，这些值可以在底层值表示中表示（底层值表示始终是某种整数类型）。准则建议二元运算符的两个操作数具有相同的枚举类型，这限制了但并未阻止创建未在枚举常量列表中表示的值的可能性。

Whether or not the creation of a value that is not represented in the list of enumeration constants is considered to be acceptable depends on the interpretation given to what value means. The approach taken by these coding guideline subsections is to address the issue from the point of view of the operators that might be expected to apply to the given enumeration type (these are discussed in the C sentence for the respective operators. The following example shows two possibilities:

创建未在枚举常量列表中表示的值是否被认为是可接受的，取决于对“值”含义的解释。这些编码指南小节采取的方法是，从可能适用于给定枚举类型的运算符的角度来解决这个问题（这些运算符在各自运算符的 C 语句中讨论。以下示例展示了两种可能性：

```
enum roman_rep {
    I = 1,
    V = 5,
    X = V+V,
    L = X+X,
    C = L+L,
    D = C+V,
    M = C+X
} X;

enum termios_c_iflag { /* A list of bitwise distinct values. */
    BRKINT = 0x01,
    ICRNL = 0x02,
    IGNBRK = 0x04,
    IGNCR = 0x10,
    IGNPAR = 0x20,
    INLCR = 0x040
} Y;

void f(void)
{
    x= V+Y;    /* Create a value whose arithmetic value is
               represented. */
    x= X+I;    /* Create a value whose arithmetic value is not represented. */
    y= ICRNL | IGNPAR; /* Create a value whose bit-set is represented. */
    y= IGNCR << 8;    /* Create a value whose bit-set is not represented. */
}
```

The enumerated type is incomplete until after the } that terminates the list of enumerator declarations.

枚举类型在终止枚举者声明列表的 } 之后才是完整的。

### Commentary

### 注释

This sentence is a special case of one given elsewhere.

此句是其他地方给出的某句的特例。

### C90

### C90

The C90 Standard did not specify when an enumerated type was completed.

C90 标准未指定枚举类型何时完成。

### C++

### C++

The C++ Standard neither specifies that the enumerated type is incomplete at any point or that it becomes complete at any point.

C++ 标准既未指定枚举类型在任何点都是不完整的，也未指定它在任何点变得完整。

Following the closing brace of an enum-specifier, each enumerator has the type of its enumeration

在枚举说明符的右花括号之后，每个枚举者都具有其枚举的类型。

### Example

### 示例

The definition:

```
enum e_tag { e1 = sizeof(enum e_tag));
```

is not permitted (it is not possible to take the size of an incomplete type). But:

```
enum e_tag { e1, e2 } eobj[sizeof(enum e_tag)];
```

is conforming.

以下定义：

```
enum e_tag { e1 = sizeof(enum e_tag));
```

是不允许的（不可能获取不完整类型的大小）。但：

```
enum e_tag { e1, e2 } eobj[sizeof(enum e_tag)];
```

是符合标准的。

### 1450 EXAMPLE The following fragment:

### 1450 示例 以下片段：

```
enum hue { chartreuse, burgundy, claret=20, winedark };
enum hue col, *cp;
col = claret;
cp = &col;
if (*cp == burgundy)
/* ... */
```

makes hue the tag of the enumeration, and then declares col as an object that has that type and cp as a pointer to an object that has that type. The enumerated values are in the set { 0, 1, 20, 21 }. 

使 hue 成为枚举的标记，然后声明 col 为具有该类型的对象，cp 为指向具有该类型的对象的指针。枚举值在集合 { 0, 1, 20, 21 } 中。

### C++

### C++

The equivalent example in the C++ Standard uses the enumeration names red, yellow, green and blue.

C++ 标准中的等效示例使用枚举名称 red、yellow、green 和 blue。

### Other Languages

### 其他语言

In Pascal this example could be written as (no explicit assignment of values is supported):

```
type
hue : ( chartreuse, burgundy, claret, winedark );
```

and in Ada as:

```
type
hue is (chartreuse, burgundy, claret, winedark );
for hue use (chartreuse => 0, burgundy => 1, claret => 20, winedark => 21);
```

在 Pascal 中，此示例可以写成（不支持显式赋值）：

```
type
hue : ( chartreuse, burgundy, claret, winedark );
```

在 Ada 中，写为：

```
type
hue is (chartreuse, burgundy, claret, winedark );
for hue use (chartreuse => 0, burgundy => 1, claret => 20, winedark => 21);
```

### 1451 Forward references: tags (6.7.2.3).

### 1451 前向引用：标记 (6.7.2.3)。

1452 107) Thus, the identifiers of enumeration constants declared in the same scope shall all be distinct from each other and from other identifiers declared in ordinary declarators.

1452 107) 因此，在同一作用域中声明的枚举常量的标识符应彼此互异，并且与在普通声明符中声明的其他标识符互异。

### Commentary

### 注释

This requirement can be deduced from the fact that enumeration constants are in the same name space as ordinary identifiers, they have no linkage, and that only one identifier with these attributes shall (a constraint) be declared in the same scope.

此要求可以从以下事实推导出来：枚举常量与普通标识符位于同一名称空间，它们没有链接，并且在同一作用域中只能声明一个具有这些属性的标识符（这是一个约束）。

### C++

### C++

The C++ Standard does not explicitly make this observation.

C++ 标准未明确做出此观察。

### Other Languages

### 其他语言

Ada permits the same identifier to be defined as an enumeration constant in a different enumerated type in the same scope. References to such identifiers have to be explicitly disambiguated.

Ada 允许在同一作用域中将相同的标识符定义为不同枚举类型的枚举常量。对这些标识符的引用必须显式消歧。

108) An implementation may delay the choice of which integer type until all enumeration constants have been seen.

108) 实现可以推迟选择哪种整数类型，直到所有枚举常量都被看到为止。

### Commentary

### 注释

This footnote is discussing the behavior of a translator that processes the source in a single pass. Many translators operate in a single pass and this behavior enables this form of implementation to continue to be used.

此脚注讨论的是以单遍方式处理源代码的翻译器的行为。许多翻译器以单遍方式运行，这种行为使得这种形式的实现得以继续使用。

An enumerated type is incomplete until after the closing }, and there are restrictions on where an incomplete type can be used, based on the size of an object of that type. One situation where the size may be needed is in determining the representation used by an implementation of a pointer to a scalar type (there is no flexibility for pointers to structure and union types). An implementation does not know the minimum storage requirements needed to represent an object having an enumerated type until all of the members of that type had been processed. In the example below, a single pass implementation, that minimizes the storage allocated, and uses different representations for pointers to different scalar types, would not be able to evaluate sizeof(enum e_T *) at the point its value is needed to give a value to e2.

枚举类型在右花括号 } 之后才是完整的，并且基于该类型对象的大小，对不完整类型可以使用的位置存在限制。可能需要大小的一种情况是确定实现用于指向标量类型的指针的表示（指向结构和联合类型的指针没有灵活性）。在处理完该类型的所有成员之前，实现不知道表示具有枚举类型的对象所需的最小存储要求。在以下示例中，一种单遍实现，它最小化分配的存储，并为指向不同标量类型的指针使用不同的表示，将无法在需要其值来为 e2 赋值的点上计算 sizeof(enum e_T *)。

```
struct s_T;
enum e_T;
e1=sizeof(struct s_T *),
e2=sizeof(enum e_T *),
};
```

### C90

### C90

The C90 Standard did not make this observation about implementation behavior.

C90 标准未就实现行为做出此观察。

### C++

### C++

This behavior is required of a C++ implementation because:

> The underlying type of an enumeration is an integral type that can represent all the enumerator values defined in the enumeration.

C++ 实现要求这种行为，因为：

> 枚举的底层类型是一种可以表示枚举中定义的所有枚举者值的整数类型。

### Common Implementations

### 常见实现

Some implementations unconditionally assign the type int to all enumerated types. Others assign the integer type with the lowest rank that can represent the values of all of the enumeration constants.

某些实现无条件地将 int 类型分配给所有枚举类型。其他实现分配能够表示所有枚举常量值的最低等级的整数类型。

## 6.7.2.3 Tags

## 6.7.2.3 标记

A specific type shall have its content defined at most once.

特定类型的内容最多只能定义一次。

### Commentary

### 注释

The general requirement that an identifier with no linkage not be declared more than once does not apply to tags. An identifier denoting the same tag can be declared zero or more times if no content is defined. Among these declarations can be one that defines the content. What constitutes content is specified elsewhere.

没有链接的标识符不应被声明多次的一般要求不适用于标记。如果未定义内容，表示相同标记的标识符可以被声明零次或多次。在这些声明中，可以有一个定义内容。什么构成内容在其他地方指定。

### C90

### C90

This requirement was not explicitly specified in the C90 Standard (although it might be inferred from the wording), but was added by the response to DR #165.

此要求在 C90 标准中未明确指定（尽管可能从措辞中推断出来），但由对 DR #165 的回复添加。

### C++

### C++

The C++ Standard does not classify the identifiers that occur after the enum, struct, or union keywords as tags. There is no tag namespace. The identifiers exist in the same namespace as object and typedef identifiers. This namespace does not support multiple definitions of the same name in the same scope (3.3p4). It is this C++ requirement that enforces the C one given above.

C++ 标准不将出现在 enum、struct 或 union 关键字之后的标识符分类为标记。不存在标记名称空间。这些标识符与对象和 typedef 标识符位于同一名称空间中。该名称空间不支持在同一作用域中对同一名称进行多个定义 (3.3p4)。正是这个 C++ 要求强制执行了上面给出的 C 要求。

1455 Where two declarations that use the same tag declare the same type, they shall both use the same choice of struct, union, or enum.

1455 当两个使用相同标记的声明声明相同类型时，它们都应使用相同的 struct、union 或 enum 选择。

### Commentary

### 注释

This sentence was added by the response to DR #251. The following code violates this constraint:

此句由对 DR #251 的回复添加。以下代码违反此约束：

```
struct T {
    int mem;
};
union T; /* Constraint violation. */
```

### C90

### C90

The C90 Standard did not explicitly specify this constraint. While the behavior was therefore undefined, it is unlikely that the behavior of any existing code will change when processed by a C99 translator (and no difference is flagged here).

C90 标准未明确指定此约束。因此行为未定义，但现有代码在由 C99 翻译器处理时，其行为不太可能发生变化（此处未标记任何差异）。

### C++

### C++

> The class-key or enum keyword present in the elaborated-type-specifier shall agree in kind with the declaration to which the name in the elaborated-type-specifier refers.

> 详细类型说明符中存在的 class-key 或 enum 关键字应在种类上与详细类型说明符中的名称所引用的声明一致。

### Common Implementations

### 常见实现

Early translators allowed the struct and union keywords to be intermixed (i.e., the above example was considered to be valid).

早期的翻译器允许 struct 和 union 关键字混用（即，上述示例被认为是有效的）。

1456 A type specifier of the form

```
enum identifier
```

without an enumerator list shall only appear after the type it specifies is complete.

1456 形式为

```
enum identifier
```

且没有枚举者列表的类型说明符，只能在其指定的类型完成后出现。

### Commentary

### 注释

Incomplete types are needed to support the declaration of mutually recursive structure and union types. It is not possible to create a mutually recursive enumerated type and a declaration making use of self-referencing recursion is an edge case that does not appear to be of practical use.

不完整类型用于支持互递归结构和联合类型的声明。不可能创建互递归的枚举类型，并且利用自引用递归的声明是一种边缘情况，似乎没有实际用途。

### C90

### C90

This C99 requirement was not specified in C90, which did not containing any wording that ruled out the declaration of an incompletely enumerated type (and confirmed by the response to DR #118). Adding this constraint brings the behavior of enumerated types in line with that for structure and union types. Source code containing declarations of incomplete enumerator types will cause C99 translators to issue a diagnostic, where a C99 translator was not required to issue one.

此 C99 要求在 C90 中未指定，C90 中没有任何措辞排除了声明不完整枚举类型（已由对 DR #118 的回复确认）。添加此约束使枚举类型的行为与结构和联合类型保持一致。包含不完整枚举者类型声明的源代码将导致 C99 翻译器发出诊断，而 C99 翻译器之前不需要发出诊断。

```
enum E1 { ec_1 = sizeof( enum E1 ); }; /* Constraint violation in C99. */
enum E2 { ec_2 = sizeof( enum E2 ); }; /* Constraint violation in C99. */
```

### C++

### C++

> [Note: if the elaborated-type-specifier designates an enumeration, the identifier must refer to an already declared enum-name.

> [注意：如果详细类型说明符指定一个枚举，则标识符必须引用已声明的枚举名称。

