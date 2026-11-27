

```
S::S(S&) = default;
// OK: defines copy constructor

— end example]
```

显式默认函数和隐式声明函数统称为默认函数，实现应为它们提供隐式定义（12.1、12.4、12.8），这可能意味着将它们定义为删除。如果函数是用户声明且在其首次声明时未显式默认或删除，则该函数为用户提供。用户提供的显式默认函数（即在首次声明后显式默认）在其显式默认的位置定义；如果此类函数被隐式定义为删除，则程序格式错误。[注：在首次声明后将函数声明为默认可以提供高效执行和简洁定义，同时使不断发展的代码库能够拥有稳定的二进制接口。——注结束]

```
[ Example:
struct trivial {
trivial() = default;
trivial(const trivial&) = default;
trivial(trivial&&) = default;
trivial& operator=(const trivial&) = default;
trivial& operator=(trivial&&) = default;
~trivial() = default;
};

struct nontrivial {
nontrivial();
};
nontrivial::nontrivial() = default; // not first declaration
— end example ]
```

## 8.4.3 删除的定义 [decl.fct.def.delete]

形式为：
attribute-specifier-seq_opt decl-specifier-seq_opt declarator virt-specifier-seq_opt = delete ;
的函数定义称为删除定义。带有删除定义的函数也称为删除函数。

隐式或显式引用删除函数（声明除外）的程序格式错误。[注：这包括隐式或显式调用该函数以及形成指向该函数的指针或指向成员的指针。即使在非潜在求值的表达式中的引用也适用。如果函数被重载，只有在重载决议选择了该函数时才会引用它。虚函数的隐式 odr-use（3.2）本身不构成引用。——注结束]

```
[ Example: One can enforce non-default-initialization and non-integral initialization with
struct onlydouble {
onlydouble() = delete;
onlydouble(std::intmax_t) = delete; // OK, but redundant
onlydouble(double);
};
— end example ]
```

```
[ Example: One can prevent use of a class in certain new-expressions by using deleted definitions of a user-declared operator new for that class.
struct sometype {
void operator new(std::size_t) = delete;
void operator new[](std::size_t) = delete;
};
sometype* p = new sometype; // error, deleted class operator new
sometype* q = new sometype[3]; // error, deleted class operator new[]
— end example]
```

[示例：可以通过使用拷贝构造函数和拷贝赋值运算符的删除定义，然后提供移动构造函数和移动赋值运算符的默认定义，使类不可拷贝，即仅可移动。

```
struct moveonly {
    moveonly() = default;
    moveonly(const moveonly&) = delete;
    moveonly(moveonly&&) = default;
    moveonly& operator=(const moveonly&) = delete;
    moveonly& operator=(moveonly&&) = default;
    ~moveonly() = default;
};
moveonly* p;
moveonly q(cp); // error, deleted copy constructor
```

— end example]

4 删除定义隐式为内联函数（7.1.6）。[注：单一定义规则（3.2）适用于删除定义。——注结束] 函数的删除定义应为该函数的首次声明，或者对于函数模板的显式特例化，应为该特例化的首次声明。隐式声明的分配或释放函数（3.7.4）不得定义为删除。[示例：

```
struct sometype {
    sometype();
};
sometype::sometype() = delete; // ill-formed; not first declaration
```

— end example]

## 8.5 分解声明

1 分解声明将标识符列表中的标识符 v0、v1、v2、... 引入为名称（3.3.1）。令 cv 表示 decl-specifier-seq 中的 cv 限定符。首先，引入一个具有唯一名称 e 的变量。如果初始化器中的赋值表达式具有数组类型 A 且没有 ref-qualifier，则 e 的类型为 cv A，并且每个元素根据初始化器的形式从赋值表达式的对应元素进行拷贝初始化或直接初始化。否则，e 仿佛由以下方式定义：

```
attribute-specifier-seq_opt decl-specifier-seq ref-qualifier_opt e = initializer ;
```

其中该声明永远不会被解释为函数声明，声明中除 declarator-id 以外的部分取自相应的分解声明。id-expression e 的类型称为 E。[注：E 永远不是引用类型（第 5 章）。——注结束]

2 如果 E 是元素类型为 T 的数组类型，则标识符列表中的元素数量应等于 E 的元素数量。每个 vi 是指向数组中第 i 个元素的左值的名称，其类型为 T；引用的类型为 T。[注：T 的顶层 cv 限定符为 cv。——注结束] [示例：

```
auto f() -> int(&)[2];
auto [x, y] = f(); // x and y refer to elements in a copy of the array return value
auto& [xr, yr] = f(); // xr and yr refer to elements in the array referred to by f's return value
```

— end example]

3 否则，如果限定-id std::tuple_size<E> 命名一个完整类型，则表达式 std::tuple_size<E>::value 应为格式良好的整型常量表达式，且标识符列表中的元素数量应等于该表达式的值。非限定-id get 在 E 的作用域中通过类成员访问查找（3.4.5）进行查找，如果找到至少一个声明，则初始化器为 e.get<1>()。否则，初始化器为 get<1>(e)，其中 get 在关联命名空间（3.4.2）中查找。在任一情况下，get<1> 被解释为模板-id。[注：不执行普通非限定查找（3.4.1）。——注结束] 在任一情况下，如果实体 e 的类型是左值引用，则 e 是左值，否则是 xvalue。给定由 std::tuple_element<I, E>::type 指定的类型 T1，每个 vi 是类型为 "引用 Ti" 的变量，用初始化器进行初始化，如果初始化器是左值，则引用是左值引用，否则是右值引用；引用的类型为 Ti。

否则，E 的所有非静态数据成员应为 E 的公共直接成员或 E 的同一无歧义公共基类的成员，E 不得具有匿名联合体成员，且标识符列表中的元素数量应等于 E 的非静态数据成员数量。将 E 的非静态数据成员指定为 m0、m1、m2、...（按声明顺序），每个 vi 是指向 e 的成员 mi 的左值的名称，其类型为 cv Ti，其中 Ti 是该成员的声明类型；引用的类型为 cv Ti。如果该成员是位段，则类型为位段。[示例：

```
struct S { int xi : 2; volatile double yi; };
S f();
const auto [ x, y ] = f();
```

id-expression x 的类型为 "const int"，id-expression y 的类型为 "const volatile double"。——示例结束]

## 8.6 初始化器 [dcl.init]

声明符可以为被声明的标识符指定初始值。被声明的标识符是正在初始化的变量。8.6 其余部分描述的初始化过程也适用于由其他语法上下文指定的初始化，例如函数参数的初始化（5.2.2）或返回值的初始化（6.6.3）。

```
initializer:
    brace-or-equal-initializer
    ( expression-list )
brace-or-equal-initializer:
    = initializer-clause
    braced-init-list
initializer-clause:
    assignment-expression
    braced-init-list
initializer-list:
    initializer-clause ...opt
    initializer-list , initializer-clause ...opt
braced-init-list:
    { initializer-list ,opt }
    { }
expr-or-braced-init-list:
    expression
    braced-init-list
```

除了使用 constexpr 说明符声明的对象（参见 7.1.5）之外，变量定义中的初始化器可以由涉及字面量和先前声明的变量及函数的任意表达式组成，与变量的存储持续时间无关。[示例：

```
int f(int);
int a = 2;
```

