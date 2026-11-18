

使用时，最派生类型的大小，或数组加上分配开销的大小，分别作为相应的参数传递。[84] [注意：如果这导致调用通常的释放函数，且第一个参数不是先前调用通常分配函数的结果，或第二个参数不是该调用中的相应参数，则行为未定义（21.6.2.1, 21.6.2.2）。— 结束注意]

## 8.3.6 Alignof [expr.alignof]

alignof 表达式产生其操作数类型的对齐要求。操作数应为表示完整对象类型、其数组或对这些类型之一的引用的类型-id。

结果是类型 std::size_t 的整型常量。

当 alignof 应用于引用类型时，结果为被引用类型的对齐。当 alignof 应用于数组类型时，结果为元素类型的对齐。

## 8.3.7 noexcept 运算符 [expr.unary.noexcept]

noexcept 运算符确定其操作数（即未求值操作数（第 8 章））的求值是否可能抛出异常（18.1）。

```
noexcept ( expression )
```

noexcept 运算符的结果是类型 bool 的常量，且是纯右值。

noexcept 运算符的结果为 true，除非该表达式可能抛出异常（18.4）。

## 8.4 显式类型转换（强制转换表示法）[expr.cast]

表达式 (T) cast-expression 的结果为类型 T。如果 T 是左值引用类型或指向函数类型的右值引用，则结果为左值；如果 T 是指向对象类型的右值引用，则结果为将亡值；否则结果为纯右值。[注意：如果 T 是带 cv 限定符的非类类型，则在确定生成的纯右值的类型时会丢弃 cv 限定符；参见第 8 章。—— 结束注意]

显式类型转换可以使用函数表示法（8.2.3）、类型转换运算符（dynamic_cast、static_cast、reinterpret_cast、const_cast）或强制转换表示法来表达。

```
cast-expression:
  unary-expression
  ( type-id ) cast-expression
```

下文未提及且未由用户显式定义（15.3）的任何类型转换均格式错误。

- 4 以下转换
  - (4.1) — const_cast（8.2.11），
  - (4.2) — static_cast（8.2.9），
  - (4.3) — 后跟 const_cast 的 static_cast，
  - (4.4) — reinterpret_cast（8.2.10），或
  - (4.5) — 后跟 const_cast 的 reinterpret_cast，

可以使用显式类型转换的强制转换表示法来执行。相同的语义限制和行为适用，但例外情况是：在以下情况下执行 static_cast 时，即使基类不可访问，转换也是有效的：

- (4.6) — 派生类类型的对象指针或派生类类型的左值或右值可以分别显式转换为明确基类类型的指针或引用；

- (4.7) — 派生类类型的成员指针可以显式转换为明确非虚基类类型的成员指针；

- (4.8) — 明确非虚基类类型的对象指针、明确非虚基类类型的广义左值或明确非虚基类类型的成员指针可以分别显式转换为派生类类型的指针、引用或成员指针。

如果转换可以按上述多种方式之一解释，则使用列表中出现最早的解释，即使由此解释产生的强制转换格式错误。如果转换可以按多种方式解释为后跟 const_cast 的 static_cast，则该转换格式错误。

```
[Example:
struct A { };
struct I1 : A { };
struct D2 : A { };
struct D : I1, D2 { };
A* foo( D* p ) {
    return (A*)( p );    // ill-formed static_cast interpretation
}
— end example]
```

- 5 使用强制转换表示法的强制转换的操作数可以是类型为“指向不完整类类型的指针”的纯右值。使用强制转换表示法的强制转换的目标类型可以是“指向不完整类类型的指针”。如果操作数和目标类型都是类类型且其中一个或两者都不完整，则无论两个类之间是否存在继承关系，都未指定是使用 static_cast 解释还是 reinterpret_cast 解释。[注意：例如，如果这些类在转换单元中稍后定义，多遍编译器被允许将类之间的强制转换解释为在强制转换点它们已完整。—— 结束注意]

## 8.5 指向成员的运算符 [expr.mptr.oper]

- 1 指向成员的运算符 ->* 和 .* 按从左到右结合。
  pm-expression:
    cast-expression
    pm-expression .* cast-expression
    pm-expression ->* cast-expression

- 2 二元运算符 .* 将其第二个操作数（应为“指向 T 的成员的指针”类型）绑定到其第一个操作数（应为类 T 或 T 是其明确且可访问基类的类的广义左值）。结果是第二个操作数指定类型的对象或函数。

- 3 二元运算符 ->* 将其第二个操作数（应为“指向 T 的成员的指针”类型）绑定到其第一个操作数（应为“指向 U 的指针”类型，其中 U 为 T 或 T 是其明确且可访问基类的类）。表达式 E1->*E2 转换为等价形式 (*(E1)).*E2。

- 4 将 pm-expression.*cast-expression 缩写为 E1.*E2，E1 称为对象表达式。如果 E1 的动态类型不包含 E2 所引用的成员，则行为未定义。否则，表达式 E1 在表达式 E2 之前求值。

- 5 对 cv 限定的限制，以及操作数的 cv 限定符如何组合以产生结果的 cv 限定符，与 8.2.5 中给出的 E1.E2 的规则相同。[注意：不可能使用指向可变成员的成员指针来修改 const 类对象。例如，

```
struct S {
  S() : i(0) {}
  mutable int i;
};
void f()
{
  const S cs;
  int S::* pm = &S::i;        // pm 引用可变成员 S::i
  cs.*pm = 88;                // 格式错误：cs 是 const 对象
}
— 结束注意 ]
```

- 6 如果 .* 或 ->* 的结果是函数，则该结果只能用作函数调用运算符 () 的操作数。[示例：
```
(ptr_to_obj)->*ptr_to_mfct(10);
```
— 结束示例] 为 ptr_to_obj 所指向的对象调用 ptr_to_mfct 表示的成员函数。在对象表达式为右值的 .* 表达式中，如果第二个操作数是带有 ref 限定符 & 的指向成员函数的指针，则程序格式错误。在对象表达式为左值的 .* 表达式中，如果第二个操作数是带有 ref 限定符 && 的指向成员函数的指针，则程序格式错误。如果第二个操作数是指向数据成员的指针，则当第一个操作数为左值时 .* 表达式的结果为左值，否则为将亡值。如果第二个操作数是指向成员函数的指针，则 .* 表达式的结果为纯右值。如果第二个操作数是空成员指针值（7.12），则行为未定义。

## 8.6 乘法运算符 [expr.mul]

- 1 乘法运算符 *、/ 和 % 按从左到右结合。

```
multiplicative-expression:
  pm-expression
  multiplicative-expression * pm-expression
  multiplicative-expression / pm-expression
  multiplicative-expression % pm-expression
```

- 2 * 和 / 的操作数应具有算术类型或未作用域枚举类型；% 的操作数应具有整型或未作用域枚举类型。对操作数执行常规算术转换并确定结果的类型。

- 3 二元 * 运算符表示乘法。

- 4 二元 / 运算符产生商，二元 % 运算符产生第一个表达式除以第二个表达式的余数。如果 / 或 % 的第二个操作数为零，则行为未定义。对于整型操作数，/ 运算符产生丢弃任何小数部分的代数商；85) 如果商 a/b 可在结果类型中表示，则 (a/b)*b + a%b 等于 a；否则，a/b 和 a%b 的行为均未定义。

85) 这通常称为向零截断。

## 8.7 加法运算符 [expr.add]

- 1 加法运算符 + 和 - 按从左到右结合。对算术类型或枚举类型的操作数执行常规算术转换。

```
additive-expression:
  multiplicative-expression
  additive-expression + multiplicative-expression
  additive-expression - multiplicative-expression
```

