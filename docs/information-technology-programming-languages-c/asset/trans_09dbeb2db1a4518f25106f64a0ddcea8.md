

具有静态或线程存储期的块作用域对象的析构函数仅在其被构造时才会执行。[注：6.6.4 描述了具有静态和线程存储期的块作用域对象的销毁顺序。——注结束]

## 9.8 歧义消解 [stmt.ambig]

语法中涉及表达式语句和声明存在歧义：以函数样式显式类型转换（8.2.3）作为其最左子表达式的表达式语句，可能与第一个声明符以 ( 开头的声明无法区分。在这些情况下，该语句是一个声明。

[注：如果该语句在语法上不能是声明，则不存在歧义，因此此规则不适用。可能需要检查整个语句以确定是否属于这种情况。这消除了许多示例的歧义。[示例：假设 T 是 simple-type-specifier（10.1.7），

```
T(a)>=m = 7;        // expression-statement
T(a)++;             // expression-statement
T(a,b)<c;           // expression-statement

T(d)(int);          // declaration
T(e)(5);            // declaration
T(f) = { 1, 2 };    // declaration
T(g)(double(3));    // declaration
```

在上面的最后一个示例中，g 是指向 T 的指针，被初始化为 double(3)。这当然出于语义原因是不正确的，但这不影响语法分析。——示例结束]

其余情况均为声明。[示例：

```
class T {
  // ...
public:
  T();
  T(int);
  T(int, int);
};
T(a);               // declaration
T(ab)();            // declaration
T(c)=7;             // declaration
T(d).e=f*3;         // declaration
extern int h;       // declaration
T(g(0,2);           // declaration
— 示例结束] — 注结束]

歧义消解纯粹是语法上的；也就是说，此类语句中出现的名称的含义（除了它们是否为类型名之外），通常不会在歧义消解中使用或更改。类模板会根据需要实例化，以确定限定名称是否为类型名。歧义消解在解析之前进行，被歧义消解为声明的语句可能是一个格式不正确的声明。如果在解析过程中，模板参数中的名称绑定方式与试用解析时不同，则程序格式不正确。不需要诊断。[注：这只能发生在名称在声明中较早处被声明的情况下。——注结束] [示例：

```
struct T1 {
  int operator()(int x) { return T1(x); }
  int operator-(int x) { return x; }
  T(int) { }
};
struct T2 { T2(int){ } };

int a, (*(*b)(T2))(int), c, d;

void f() {
    // disambiguation requires this to be parsed as a declaration:
    T1(a) = 3,
    T2(4),
    (*(*b)(T2(c)))(int(d)); // allow the last part of the declaration to parse properly,
    // since it depends on T2 being a type-name
}

— 示例结束 —
```

## 10 声明 [dcl.dcl]

1 声明通常指定名称的解释方式。声明的形式为

```
declaration-seq:
declaration
declaration-seq declaration
declaration:
block-declaration
noptr-declarator-function-declaration
function-definition
template-declaration
explicit-instantiation
explicit-specialization
linkage-specification
namespace-definition
empty-declaration
attribute-declaration
block-declaration:
simple-declaration
asm-definition
namespace-alias-definition
using-declaration
static-directive
static_assert-declaration
alias-declaration
opaque-enum-declaration
noptr-declarator-function-declaration:
attribute-specifier-seq_opt declarator ;
alias-declaration:
using identifier attribute-specifier-seq_opt = defining-type-id ;
simple-declaration:
decl-specifier-seq init-declarator-list_opt ;
attribute-specifier-seq decl-specifier-seq init-declarator-list ;
attribute-specifier-seq decl-specifier-seq ref-qualifier_opt [ identifier-list ] initializer ;
static_assert-declaration:
static_assert ( constant-expression ) ;
static_assert ( constant-expression , string-literal ) ;
empty-declaration:
;
attribute-declaration:
attribute-specifier-seq ;
```

[注：asm-definitions 在 10.4 中有描述，linkage-specifications 在 10.5 中有描述。Function-definitions 在 11.4 中有描述，template-declarations 和 deduction-guides 在第 17 章中有描述。Namespace-definitions 在 10.3.1 中有描述，using-declarations 在 10.3.3 中有描述，using-directives 在 10.3.4 中有描述。——注结束]

2 形式为 attribute-specifier-seq_opt decl-specifier-seq_opt init-declarator-list_opt ; 的 simple-declaration 或 noptr-declarator-function-declaration 分为三个部分。Attributes 在 10.6 中描述。decl-specifiers（即 decl-specifier-seq 的主要组成部分）在 10.1 中描述。declarators（即 init-declarator-list 的组成部分）在第 11 章中描述。attribute-specifier-seq 归属于 init-declarator-list 的 declarators 所声明的每个实体。[注：在实体的声明中，归属于该实体的属性可以出现在声明的开头以及该声明的 declarator-id 之后。——注结束] [示例：

```
[noreturn] void f [noreturn] (); // OK
```

3 除非另有规定，否则 attribute-declaration 的含义由实现定义。

4 声明出现在一个作用域（6.3）中；作用域规则在 6.4 中总结。声明函数或定义类、命名空间、模板或函数的声明还包含一个或多个嵌套作用域。这些嵌套作用域又可以包含嵌套的声明。除非另有说明，第 10 章中关于声明或其子组件内部、属于或包含的组件的表述，仅指该声明中未嵌套在声明内嵌套作用域中的那些组件。

5 在 simple-declaration 中，可选的 init-declarator-list 仅在声明类（第 12 章）或枚举（10.2）时可以省略，即当 decl-specifier-seq 包含 class-specifier、带有 class-key 的 elaborated-type-specifier（12.1）或 enum-specifier 时。在这些情况下，以及每当 decl-specifier-seq 中存在 class-specifier 或 enum-specifier 时，这些说明符中的标识符是声明所声明的名称之一（作为类名、枚举名或枚举常量，具体取决于语法）。在这种情况下，decl-specifier-seq 应将一个或多个名称引入程序，或重新声明由先前声明引入的名称。[示例：

```
enum { }; // ill-formed
typedef class { }; // ill-formed
```

6 在 static_assert-declaration 中，constant-expression 应为类型为 bool 的上下文转换常量表达式（8.20）。如果转换后表达式的值为 true，则该声明无效。否则，程序格式不正确，生成的诊断消息（4.1）应包含 string-literal 的文本（如果提供），但基本源字符集（5.3）之外的字符不需要出现在诊断消息中。[示例：

```
static_assert(char(-1) < 0, "this library requires plain 'char' to be signed");
```

7 empty-declaration 没有效果。

8 带有 identifier-list 的 simple-declaration 称为结构化绑定声明（11.5）。decl-specifier-seq 只能包含类型说明符 auto（10.1.7.4）和 cv-限定符。initializer 应为形式 "= assignment-expression"、形式 "{ assignment-expression }" 或形式 "( assignment-expression )"，其中 assignment-expression 为数组或非联合类类型。

9 init-declarator-list 中的每个 init-declarator 包含恰好一个 declarator-id，即该 init-declarator 所声明的名称，也是该声明所声明的名称。decl-specifier-seq 中的 defining-type-specifiers（10.1.7）和 init-declarator 的递归 declarator 结构描述一个类型（11.3），然后将该类型与 init-declarator 所声明的名称关联。

10 如果 decl-specifier-seq 包含 typedef 说明符，则该声明称为 typedef 声明，每个 init-declarator 的名称被声明为 typedef-name，与其关联的类型同义（10.1.3）。如果 decl-specifier-seq 不包含 typedef 说明符，则当名称关联的类型为函数类型（11.3.5）时，该声明称为函数声明，否则称为对象声明。

