

与源glvalue为同一对象，但具有指定类型。[注：也就是说，对于左值，引用转换reinterpret_cast<T&>(x)与使用内置&和*运算符的转换*reinterpret_cast<T*>(&x)效果相同（reinterpret_cast<T&&>(x)亦然）。— 结束注] 不会创建临时对象，不会进行拷贝，也不会调用构造函数（12.1）或转换函数（12.3）。75)

## 5.2.11 Const cast [expr.const.cast]

- 1 表达式const_cast<T>(v)的结果类型为T。如果T是对象类型的左值引用，则结果为左值；如果T是对象类型的右值引用，则结果为xvalue；否则，结果为prvalue，并且对表达式v执行值到右值（4.1）、数组到指针（4.2）和函数到指针（4.3）的标准转换。可以使用const_cast显式执行的转换如下列所示。不得使用const_cast显式执行其他转换。

- 2 [注：在本节限制范围内，表达式可以使用const_cast运算符转换为其自身类型。— 结束注]

- 3 对于两个相似类型T1和T2（4.5），类型T1的prvalue可以使用const_cast显式转换为类型T2。const_cast的结果引用原始实体。[示例：
```
typedef int *A[3]; // array of 3 pointer to int
typedef const int *const CA[3]; // array of 3 const pointer to const int

CA &rr = A; // OK, reference binds to temporary array object after qualification conversion to type CA
A &rr1 = const_cast<CA&>(CA{}); // error: temporary array decayed to pointer
A &rr2 = const_cast<A&&>(CA{}); // OK

— end example
```

- 4 对于两个对象类型T1和T2，如果指向T1的指针可以使用const_cast显式转换为类型“指向T2的指针”，则还可以进行以下转换：
  (4.1) — 类型T1的左值可以使用转换const_cast<T2&>显式转换为类型T2的左值；
  (4.2) — 类型T1的glvalue可以使用转换const_cast<T2&&>显式转换为类型T2的xvalue；以及
  (4.3) — 如果T1是类类型，类型T1的prvalue可以使用转换const_cast<T2&&>显式转换为类型T2的xvalue。

如果操作数是glvalue，引用const_cast的结果引用原始对象；否则引用应用临时物化转换（4.4）后的结果。

- 5 空指针值（4.11）转换为目标类型的空指针值。空成员指针值（4.12）转换为目标类型的空成员指针值。

- 6 [注：取决于对象的类型，通过const_cast去除const限定符76后产生的指针、左值或指向数据成员的指针进行写操作可能产生未定义行为（7.1.7.1）。— 结束注]

- 7 从类型T1到类型T2的转换去除const性，如果T1和T2不同，且存在T1的cv分解（4.5）产生n，使得T2具有形式
cv₁² P₂² cv₁² P₁² ··· cvₙ₋₁¹ Pₙ₋₁¹ cvₙ¹ U₂
的cv分解，且不存在将T1转换为
cv₀⁰ P₀⁰ cv₁¹ P₁¹ ··· cvₙ₋₁¹ Pₙ₋₁¹ cvₙ¹ U₁
的资格转换。

- 8 使用左值引用转换将类型T1的左值转换为类型T2的左值，或使用右值引用转换将类型T1的表达式转换为类型T2的xvalue，如果将类型“指向T1的prvalue”转换为类型“指向T2”去除了const性，则该转换去除const性。

75) 这有时被称为类型擂台...
76) const_cast不仅限于去除const限定符的转换。

> [注：仅涉及cv限定符变化的一些转换无法使用const_cast完成。例如，函数指针之间的转换不在涵盖范围内，因为此类转换导致的值的使用会引起未定义行为。出于同样的原因，成员函数指针之间的转换，特别是从指向const成员函数的指针到指向非const成员函数的指针的转换，也不在涵盖范围内。— 结束注 ]

## 5.3 Unary expressions [expr.unary]

- 1 带有单目运算符的表达式自右向左结合。
```
unary-expression:
postfix-expression
++ cast-expression
-- cast-expression
- cast-expression
unary-operator cast-expression
sizeof unary-expression
sizeof ( type-id )
sizeof ... ( identifier )
alignof ( type-id )
noexcept-expression
new-expression
delete-expression
unary-operator: one of
* & + - ! ~
```

### 5.3.1 Unary operator operators [expr.unary.op]

- 1 一元*运算符执行间接寻址：应用该运算符的表达式应为指向对象类型的指针，或指向函数类型的指针，结果为引用表达式所指向对象或函数的左值。如果表达式的类型为“指向T”，则结果的类型为“T”。[注：通过指向不完全类型（cv void除外）的指针进行间接寻址是有效的。由此获得的左值可以以有限方式使用（例如，用于初始化引用）；此左值不得转换为prvalue，参见4.1。— 结束注]

- 2 以下每个一元运算符的结果均为prvalue。

- 3 一元&运算符的结果是指向其操作数的指针。操作数应为左值或限定-id。如果操作数是限定-id，命名某个类C的非静态或变体成员m，类型为T，则结果类型为“指向类C类型T的成员的指针”，并且是指定C::m的prvalue。否则，如果表达式的类型为T，则结果类型为“指向T的指针”，并且是指定对象（1.7）的地址或指向指定函数的指针的prvalue。[注：特别是，类型为“cv T”的对象的地址为“指向cv T的指针”，具有相同的cv限定。— 结束注] 为了指针算术（5.7）和比较（5.9, 5.10）的目的，以这种方式取地址的非数组元素的对象被视为属于具有一个类型T元素的数组。[示例：
```
struct A { int i; };
struct B : A { };
... &B::i ... // has type int A::*
int a;
int* p1 = &a;
int* p2 = p1 + 1; // defined behavior
bool b = p2 > p1; // defined behavior, with value true
— end example
``` [注：由可变非静态数据成员（7.1.1）形成的指向成员的指针不反映与非静态数据成员关联的mutable说明符。— 结束注]

- 4 只有在使用显式`&`且其操作数是未用括号括起来的`qualified-id`时，才会形成指向成员的指针。[注：也就是说，表达式`&(qualified-id)`（其中`qualified-id`用括号括起来）不形成类型为“指向成员的指针”的表达式。`qualified-id`本身也不形成，因为不存在从非静态成员函数的`qualified-id`到类型“指向成员函数的指针”的隐式转换，就像从函数类型的左值到类型“指向函数的指针”的隐式转换一样（4.3）。`&unqualified-id`也不是指向成员的指针，即使在`unqualified-id`所在类的作用域内也是如此。— 结束注]

- 5 如果&应用于不完全类类型的左值，且完整类型声明了`operator&()`，则该运算符是具有内置含义还是调用运算符函数是未指定的。`&`的操作数不得是位段。

- 6 重载函数（第13章）的地址只能在能够唯一确定所引用的重载函数版本的上下文中取得（参见13.4）。[注：由于上下文可能确定操作数是静态还是非静态成员函数，上下文也可能影响表达式的类型是“指向函数的指针”还是“指向成员函数的指针”。— 结束注]

- 7 一元+运算符的操作数应具有算术类型、无作用域枚举类型或指针类型，结果为参数的值。对整型或枚举操作数执行整型提升。结果的类型为提升后操作数的类型。

- 8 一元-运算符的操作数应具有算术类型或无作用域枚举类型，结果为其操作数的负值。对整型或枚举操作数执行整型提升。无符号量的负值通过从2^n中减去其值来计算，其中n是提升后操作数的位数。结果的类型为提升后操作数的类型。

- 9 逻辑非运算符!的操作数上下文转换为bool（第4章）；如果转换后的值为false，则其值为true，否则为false。结果的类型为bool。

- 10 ~的操作数应具有整型或无作用域枚举类型；结果为其操作数的按位取反。执行整型提升。结果的类型为提升后操作数的类型。当~后面跟着类名或decltype-specifier时，语法存在歧义。该歧义通过将~视为一元取反运算符而非命名析构函数的非限定-id的开始来解决。[注：由于语法不允许运算符跟在.、->或::标记之后，成员访问表达式或限定-id中跟在类名或decltype-specifier后的~被明确解析为析构函数名。— 结束注]

### 5.3.2 Increment and decrement [expr.pre.incr]

- 1 前置++的操作数通过加1进行修改。操作数应为可修改的左值。操作数的类型应为除cv bool以外的算术类型，或指向完全定义的对象类型的指针。结果为更新后的操作数；它是左值，如果操作数是位段，则它也是位段。表达式++x等价于x+=1。[注：有关转换的信息，请参见加法（5.7）和赋值运算符（5.18）的讨论。— 结束注]

- 2 前置--的操作数通过减1进行修改。前置--的操作数要求及其结果的属性，其余与前置++相同。[注：对于后置自增和自减，参见5.2.6。— 结束注]

### 5.3.3 Sizeof [expr.sizeof]

- 1 sizeof运算符返回其操作数对象表示中占用的字节数。操作数要么是表达式（即未求值操作数，第5章），要么是带括号的type-id。sizeof运算符不得应用于具有函数类型或不完全类型的表达式、此类类型的带括号名称，或指定位段的glvalue。sizeof(char)、sizeof(signed char)和sizeof(unsigned char)均为1。对任何其他基本类型（3.9.1）应用sizeof的结果由实现定义。[注：特别是，sizeof(bool)、sizeof(char16_t)、sizeof(char32_t)和

