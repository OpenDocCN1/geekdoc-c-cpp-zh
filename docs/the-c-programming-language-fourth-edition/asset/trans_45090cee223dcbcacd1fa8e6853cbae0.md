
表示为用户定义类型。例如，如果你在 C++ 中需要复数运算、矩阵代数、逻辑信号或字符串，你可以使用类来表示这些概念。为这样的类定义运算符有时可以让程序员提供一种比仅使用基本函数记法更传统、更方便的对象操作记法。考虑：

```
class complex {
// very simplified complex
double re, im;
public:
complex(double r, double i) :re{r}, im{i} { }
complex operator+(complex);
complex operator*(complex);
};
```

这定义了复数概念的一种简单实现。复数由一对双精度浮点数表示，并通过运算符 + 和 * 进行操作。

程序员定义 `complex::operator+()` 和 `complex::operator*()` 分别为 + 和 * 提供含义。例如，如果 b 和 c 是 complex 类型，b+c 表示 b.operator+(c)。现在我们可以近似地表示复数表达式的常规解释：

```
void f()
{
complex a = complex{1,3.1};
complex b {1.2, 2};
complex c {b};
a = b+c;
b = b+c*a;
c = a*b+complex(1,2);
}
```

通常的优先级规则仍然适用，因此第二条语句表示 b=b+(c*a)，而不是 b=(b+c)*a。

注意，C++ 语法被写成使得 {} 记法只能用于初始化器和赋值语句的右侧：

```
void g(complex a, complex b)
{
a = {1,2}; // OK: right hand side of assignment
a += {1,2}; // OK: right hand side of assignment
b = a+{1,2}; // syntax error
b = a+complex{1,2}; // OK
g(a,{1,2}); // OK: a function argument is considered an initializer
{a,b} = {b,a}; // syntax error
}
```

似乎没有根本理由不在更多地方使用 {}，但编写一种允许在表达式中任何地方使用 {} 的语法所面临的技术问题（例如，你如何知道分号后的一个 { 是表达式的开始还是块的开始？），以及给出良好错误消息的需求，导致 {} 在表达式中的使用更为有限。

## 18.1 节 引言

运算符重载最明显的一些用途是用于数值类型。然而，用户定义运算符的用途并不限于数值类型。例如，通用而抽象的接口设计通常会导致使用 `->`、`[]` 和 `()` 这样的运算符。

## 18.2 运算符函数

可以声明为以下运算符（§10.3）定义含义的函数：

- `+`
- `-`
- `*`
- `/`
- `%`
- `^`
- `&`
- `|`
- `~`
- `!`
- `=`
- `<`
- `>`
- `+=`
- `-=`
- `*=`
- `/=`
- `%=`
- `^=`
- `&=`
- `|=`
- `<< >> >>=`
- `<<=`
- `== != <=`
- `>= &&`
- `|| ++`
- `--`
- `->*`
- `,`
- `->` `[]`
- `()` `new`
- `new[]`
- `delete`
- `delete[]`

以下运算符不能由用户定义：

- `::` — 作用域解析（§6.3.4，§16.2.12）
- `.` — 成员选择（§8.2）
- `.*` — 通过指向成员的指针进行成员选择（§20.6）

它们将名称而不是值作为第二个操作数，并提供引用成员的主要手段。允许重载它们会导致微妙的问题 [Stroustrup,1994]。

这些命名的“运算符”不能被重载，因为它们报告关于其操作数的基本事实：

- `sizeof` — 对象的大小（§6.2.8）
- `alignof` — 对象的对齐（§6.2.9）
- `typeid` — 对象的 `type_info`（§22.5）

最后，三元条件表达式运算符不能被重载（并没有特别根本的原因）：

```
?:
```

条件求值（§9.4.1）

此外，用户定义字面量（§19.2.6）通过使用 `operator""` 记法来定义。这是一种语法上的变通，因为并不存在名为 `""` 的运算符。类似地，`operator T()` 定义到类型 T 的转换（§18.4）。

不可能定义新的运算符记号，但当这组运算符不够用时，你可以使用函数调用记法。例如，使用 `pow()`，而不是 `**`。这些限制可能看起来很严苛，但更灵活的规则很容易导致歧义。例如，定义运算符 `**` 表示幂运算似乎是一项明显而简单的任务，但请再想一想。`**` 应该向左结合（如 Fortran 中）还是向右结合（如 Algol 中）？表达式 a**p 应被解释为 a*(*p) 还是 (a)**(p)？所有这类技术问题都有解决方案。然而，应用微妙的技术规则是否会导致更可读、更可维护的代码，这是非常不确定的。如果有疑问，使用命名函数。

运算符函数的名字是关键字 `operator` 后跟运算符本身，例如 `operator<<`。运算符函数可以像任何其他函数一样声明和调用。使用该运算符只是显式调用该函数的简写。例如：

```
void f(complex a, complex b)
{
complex c = a + b; // shorthand
complex d = a.operator+(b); // explicit call
}
```

给定前面 complex 的定义，这两个初始化器是同义的。

### 18.2.1 二元和一元运算符

二元运算符可以由一个接受一个参数的非静态成员函数定义，也可以由一个接受两个参数的非成员函数定义。对于任何二元运算符 @，aa@bb 可以解释为 aa.operator@(bb) 或 operator@(aa,bb)。如果两者都定义了，重载解析（§12.3）会确定使用哪一种解释（如果有的话）。例如：

```
class X {
public:
void operator+(int);
X(int);
};

void operator+(X,X);
void operator+(X,double);

void f(X a)
{
a+1; // a.operator+(1)
1+a; // ::operator+(X(1),a)
a+1.0; // ::operator+(a,1.0)
}
```

一元运算符，无论是前缀还是后缀，都可以由一个不接受参数的非静态成员函数定义，也可以由一个接受一个参数的非成员函数定义。对于任何前缀一元运算符 @@，@aa 可以解释为 aa.operator@@() 或 operator@@(aa)。如果两者都定义了，重载解析（§12.3）会确定使用哪一种解释（如果有的话）。对于任何后缀一元运算符 @@，aa@@ 可以解释为 aa.operator@@(int) 或 operator@@(aa,int)。这在 §19.2.4 中有进一步说明。如果两者都定义了，重载解析（§12.3）会确定使用哪一种解释（如果有的话）。运算符只能为其在语法（§iso.A）中定义的语法形式声明。

例如，用户不能定义一元 % 或三元 +。考虑：

```
class X {
public: // members (with implicit this pointer):
X* operator&(); // prefix unary & (address of)
X operator&(X); // binary & (and)
X operator++(int); // postfix increment (see §19.2.4)
X operator&&(X,X); // error: ternary
X operator/(); // error: unary /
};
```

```
// nonmember functions:
X operator-(X); // prefix unary minus
X operator-(X,X); // binary minus
X operator--(X,int); // postfix decrement
X operator-(); // error: no operand
X operator-(X,X,X); // error: ternary
X operator%(X); // error: unary %
```

运算符 [] 在 §19.2.1 中描述，运算符 () 在 §19.2.2 中描述，运算符 -> 在 §19.2.3 中描述，运算符 ++ 和 -- 在 §19.2.4 中描述，分配和释放运算符在 §11.2.4 和 §19.2.5 中描述。

运算符 `operator=`（§18.2.2）、`operator[]`（§19.2.1）、`operator()`（§19.2.2）和 `operator->`（§19.2.3）必须是非静态成员函数。

&&、|| 和 ,（逗号）的默认含义涉及求值顺序：第一个操作数在第二个操作数之前求值（并且对于 && 和 ||，第二个操作数并不总是被求值）。这条特殊规则不适用于用户定义的 &&、|| 和 ,（逗号）版本；相反，这些运算符完全像其他二元运算符一样处理。

### 18.2.2 运算符的预定义含义

一些内置运算符的含义被定义为等价于对相同参数的其他运算符的某种组合。例如，如果 a 是 int，++a 表示 a+=1，而这又表示 a=a+1。这种关系不适用于用户定义运算符，除非用户将它们定义为这样。例如，编译器不会从 `Z::operator+()` 和 `Z::operator=()` 的定义生成 `Z::operator+=()` 的定义。

运算符 =（赋值）、&（取地址）和 ,（求值顺序；§10.3.2）在应用于类对象时具有预定义含义。这些预定义含义可以被消除（“删除”；§17.6.4）：

```
class X {
public:
// ...
void operator=(const X&) = delete;
void operator&() = delete;
void operator,(const X&) = delete;
// ...
};
```

```
void f(X a, X b)
{
a = b; // error: no operator=()
&a; // error: no operator&()
}
```
