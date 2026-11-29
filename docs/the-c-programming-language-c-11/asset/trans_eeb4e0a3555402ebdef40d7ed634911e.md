

## 9.2 语句摘要

以下是 C++ 语句的摘要：

```
statement:
declaration
expression_opt;
{ statement-list }
try { statement-list_opt } handler-list
case constant-expression : statement
default : statement
break ;
continue ;
return expression_opt ;
goto identifier ;
identifier : statement
selection-statement
iteration-statement
selection-statement:
if ( condition ) statement
if ( condition ) statement else statement
switch ( condition ) statement
iteration-statement:
while ( condition ) statement
do statement while ( expression );
for ( for-init-statement condition_opt ; expression_opt ) statement
for ( for-init-declaration : expression ) statement
statement-list:
statement statement-list_opt
condition:
expression
type-specifier declarator = expression
type-specifier declarator { expression }
handler-list:
handler handler-list_opt
handler:
catch ( exception-declaration ) { statement-list_opt }
```

分号本身就是一条语句，即*空语句*。

位于“大括号”（即 `{` 和 `}`）内的（可能为空的）语句序列称为*块*或*复合语句*。在块中的语句内声明的名称在其块结束时超出作用域（§6.3.4）。

*声明*是一条语句，不存在赋值语句或过程调用语句；赋值和函数调用是表达式。

*for-init-statement* 必须是声明或*表达式语句*之一。请注意，两者都以*分号*结尾。

*for-init-declaration* 必须是单个未初始化变量的声明。

用于处理异常的语句，*try-块*，将在 §13.5 中描述。

### 9.3 作为语句的声明

声明是一条语句。除非变量被声明为 `static`，否则每当控制流通过该声明时，其初始化器就会执行（另见 §6.4.2）。允许在任何可以使用语句的地方（以及少数其他位置；§9.4.3，§9.5.2）使用声明的原因，是使程序员能够最大限度地减少由未初始化变量引起的错误，并允许代码具有更好的局部性。在有值可供变量持有之前，很少有理由引入变量。例如：

```cpp
void f(vector<string>& v, int i, const char* p)
{
  if (p==nullptr) return;
  if (i<0 || v.size()<i)
    error("bad index");
  string s = v[i];
  if (s == p) {
    // ...
  }
  // ...
}
```

在可执行代码之后放置声明的能力对于许多常量以及单次赋值编程风格至关重要，在该风格中，对象的值在初始化后不会更改。对于用户定义的类型，推迟变量的定义直到有合适的初始化器可用，也可以带来更好的性能。例如：

```cpp
void use()
{
  string s1;
  s1 = "The best is the enemy of the good.";
  // ...
}
```

这请求默认初始化（到空字符串），然后进行赋值。这可能比简单地初始化到所需值更慢：

```cpp
string s2 {"Voltaire"};
```

声明没有初始化器的变量的最常见原因是，需要一条语句来为其赋予所需值。输入变量是少数合理的示例之一：

```cpp
void input()  
{
    int buff[max];
    int count = 0;
    for (int i; cin>>i;) {
        if (i<0) error("unexpected negative value");
        if (count==max) error("buffer overflow");
        buff[count++] = i;
    }
    // ...
}
```

我假设 **error()** 不会返回；如果返回，此代码可能导致缓冲区溢出。通常，**push_back()**（§3.2.1.3，§13.6，§31.3.6）为这类示例提供了更好的解决方案。

## 9.4 选择语句

值可以通过 **if** 语句或 **switch** 语句进行测试：

- **if** ( *条件* ) *语句*
- **if** ( *条件* ) *语句* **else** *语句*
- **switch** ( *条件* ) *语句*

*条件* 可以是表达式或声明（§9.4.3）。

### 9.4.1 **if** 语句

在 **if** 语句中，如果条件为 **true**，则执行第一个（或唯一）语句；否则执行第二个语句（如果指定）。如果条件的求值结果不是布尔值，则（如果可能）会隐式转换为 **bool**。这意味着任何算术或指针表达式都可以用作条件。例如，如果 **x** 是整数，则

```cpp
if (x) // ...
```

意味着

```cpp
if (x != 0) // ...
```

对于指针 **p**，

```cpp
if (p) // ...
```

是对“ **p** 是否指向一个有效对象（假设已正确初始化）？”的直接测试，并等同于

```cpp
if (p != nullptr) // ...
```

请注意，“普通” **enum** 可以隐式转换为整数，然后转换为 **bool**，而 **enum class** 不能（§8.4.1）。例如：

```cpp
enum E1 { a, b };
enum class E2 { a, b };

void f(E1 x, E2 y)
{
    if (x)         // OK
    // ...
    if (y)         // error: no conversion to bool
    // ...
    if (y==E2::a)  // OK
    // ...
}
```

逻辑运算符

```text
&&  ||  !
```

最常用于条件中。运算符 `&&` 和 `||` 只有在必要时才会对第二个参数求值。例如：

```cpp
if (p && !p->count) // ...
```

仅当 `p` 不是 `nullptr` 时，才会测试 `!p->count`。

在两个各自产生值的备选方案之间进行选择时，条件表达式（§11.1.3）比 *if* 语句更能直接表达意图。例如：

```cpp
int max(int a, int b)
{
    return (a>b)?a:b;   // return the larger of a and b
}
```

名称只能在其声明的作用域内使用。特别是，它不能在 *if* 语句的另一个分支中使用。例如：

```cpp
void f2(int i)
{
    if (i) {
        int x = i+2;
        ++x;
        // ...
    }
    else {
        ++x; // error: x is not in scope
    }
    ++x;    // error: x is not in scope
}
```

*if* 语句的分支不能仅仅是一个声明。如果需要在分支中引入名称，必须将其包含在块中（§9.2）。例如：

```cpp
void f1(int i)
{
    if (i)
    int x = i+2;          // error: declaration of if-statement branch
}
```

### 9.4.2 switch 语句

switch 语句在一组备选方案（case 标签）中进行选择。case 标签中的表达式必须是整型或枚举类型的常量表达式。在 switch 语句中，一个值不能用于多个 case 标签。例如：

```cpp
void f(int i)
{
    switch (i) {
    case 2.7: // error: floating point used for case
        // ...
    case 2:
        // ...
    case 4-2: // error: 2 used twice in case labels
        // ...
    }
}
```

switch 语句也可以写成一组 if 语句。例如：

```cpp
switch (val) {
case 1:
    f();
    break;
case 2:
    g();
    break;
default:
    h();
    break;
}
```

这可以表示为：

```cpp
if (val == 1)
    f();
else if (val == 2)
    g();
else
    h();
```

含义相同，但首选第一个（switch）版本，因为操作的性质（将单个值与一组常量进行测试）是明确的。这使得 switch 语句在非平凡示例中更易于阅读。它通常还会生成更好的代码，因为没有理由反复检查单个值。相反，可以使用跳转表。

请注意，switch 的 case 必须以某种方式终止，除非你希望继续执行下一个 case。考虑：

```cpp
switch (val) {     // beware
case 1:
    cout << "case 1\n";
case 2:
    cout << "case 2\n";
default:
    cout << "default: case not found\n";
}
```

当 val==1 时调用，输出将大大让未经的人感到惊讶：

case 1
case 2
default: case not found

注释（罕见的）故意 fall-through 的 case 是个好主意，这样未注释的 fall-through 可以被视为错误。例如：

```cpp
switch (action) {      // handle (action,value) pair
    case do_and_print:
        act(action);
        // no break: fall through to print
    case print:
        print(value);
        break;
    // ...
}
```

break 是终止 case 最常见的方式，但 return 通常也很有用（§10.2.1）。

switch 语句何时应该有 default？没有单一答案适用于所有情况。一种用途是让 default 处理最常见的情况。另一种常见用途正好相反：default 操作只是一种捕获错误的方式；每个有效的备选方案都由 case 覆盖。但是，有一种情况不应使用 default：如果 switch 意在为枚举的每个枚举项提供一个 case。如果是这样，省略 default 将给编译器一个机会，警告一组与枚举项集几乎但不完全匹配的 case。例如，这几乎肯定是错误：

```cpp
enum class Vessel { cup, glass, goblet, chalice };

void problematic(Vessel v)
{
    switch (v) {
    case Vessel::cup:    /* ... */ break;
    case Vessel::glass:  /* ... */ break;
    case Vessel::goblet: /* ... */ break;
    case Vessel::goblet: /* ... */ break;
    }
}
```

