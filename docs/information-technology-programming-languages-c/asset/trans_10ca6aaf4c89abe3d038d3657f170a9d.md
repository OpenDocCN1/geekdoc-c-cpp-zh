

expansions (17.5.3)，按其出现顺序求值。也就是说，与给定初始化子句关联的每个值计算和副作用，都在初始化列表的逗号分隔列表中跟随其后的任何初始化子句关联的每个值计算和副作用之前排序。

[Note: 无论初始化的语义如何，此求值顺序均适用；例如，当初始化列表的元素被解释为构造函数调用的参数时，它也适用，尽管通常调用的参数上没有排序约束。—— end note]

5 类型为 `std::initializer_list<E>` 的对象是从初始化列表构造的，就好像实现生成并实体化（7.4）了类型为“`N const E` 的数组”的 prvalue，其中 `N` 是初始化列表中的元素数量。该数组的每个元素都用初始化列表中的对应元素进行复制初始化，并且 `std::initializer_list<E>` 对象被构造为引用该数组。[Note: 用于复制的所选构造函数或转换函数在初始化列表的上下文中应可访问（14 条款）。—— end note] 如果初始化任何元素需要收窄转换，则程序格式错误。[Example:

```cpp
struct X {
  std::initializer_list<double> v;
};
X x{ 1, 2, 3 };
```

初始化的实现方式大致等效于：

```cpp
const double __a[3] = {double(1), double(2), double(3)};
X(std::initializer_list<double>(__a, __a+3));
```

Assuming that the implementation can construct an `initializer_list` object with a pair of pointers. — end example]

6 该数组的生存期与任何其他临时对象（15.2）相同，只是从数组初始化 `initializer_list` 对象会将数组的生存期延长，恰如将引用绑定到临时对象一样。[Example:

```cpp
typedef std::complex<double> cmplx;
std::vector<cmplx> v1 = { 1, 2, 3 };

void f() {
  std::vector<cmplx> v2{ 1, 2, 3 };
  std::initializer_list<int> i3 = { 1, 2, 3 };
}

struct A {
  std::initializer_list<int> i4;
  A() : i4{ 1, 2, 3 } {} // ill-formed, would create a dangling reference
}
```

For `v1` and `v2`, the `initializer_list` object is a parameter in a function call, so the array created for `{ 1, 2, 3 }` has full-expression lifetime. For `i3`, the `initializer_list` object is a variable, so the array persists for the lifetime of the variable. For `i4`, the `initializer_list` object is initialized in the constructor's `ctor-initializer` as if by binding a temporary array to a reference member, so the program is ill-formed (15.6.2). — end example] [Note: The implementation is free to allocate the array in read-only memory if an explicit array with the same initializer could be so allocated. — end note]

7 收窄转换是一种隐式转换

(7.1) — 从浮点类型到整数类型，或

(7.2) — 从 `long double` 到 `double` 或 `float`，或从 `double` 到 `float`，除非源是常量表达式且转换后的实际值在可表示的值范围内（即使无法精确表示），或

(7.3) — 从整数类型或未作用域枚举类型到浮点类型，除非源是常量表达式且转换后的实际值能放入目标类型，并且转换回原始类型时会产生原始值，或

(7.4) — 从整数类型或未作用域枚举类型到无法表示原始类型所有值的整数类型，除非源是常量表达式且经过整型提升后的值能放入目标类型。

[Note: 如上所述，此类转换在列表初始化的顶级不允许。—— end note] [Example:

```cpp
int x = 999;        // x is not a constant expression
const int y = 999;
const int z = 99;
char c1 = x;        // error: might narrow
char c2{x};         // OK, though it might narrow (in this case, it does narrow)
char c3(y);         // error: might narrow
char c4(z);         // error: narrows (assuming char is 8 bits)
unsigned char uc1 = {5}; // OK: no narrowing needed
unsigned char uc2 = {-1}; // error: narrows
unsigned int ui1 = {-1}; // error: narrows
signed int si1 = 
    { (unsigned int)-1 }; // error: narrows
int ii = {2.0};     // error: narrows
float f1 { x };     // error: might narrow
float f2 { 7 };     // OK: 7 can be exactly represented as a float
int f(int);
{ 2, f(2), f(2.0) }; // OK: the double-to-int conversion is not at the top level
— end example]
```

## 12 类 [class]

1 类是一种类型。其名称在其作用域内成为类名称（12.1）。

```
class-name:
  identifier
  simple-template-id
```

类说明符和 elaborated-type-specifiers（10.1.7.3）用于构造类名称。类的对象由一系列（可能为空）的成员和基类对象组成。

```
class-specifier:
  class-head { member-specification_opt }
class-head:
  class-key attribute-specifier-seq_opt class-head-name class-virt-specifier_opt base-clause_opt
  class-key attribute-specifier-seq_opt base-clause_opt
class-head-name:
  nested-name-specifier_opt class-name
class-virt-specifier:
  final
class-key:
  class
  struct
  union
```

类说明符的 class-head 省略 class-head-name 时，定义一个未命名类。[Note: 因此未命名类不能是 final。—— end note]

2 类名称在其声明所在的作用域中，紧随类名称被看到后立即插入该作用域。类名称也插入到类自身的作用域中；这称为注入类名称。为了访问检查，注入类名称被视为公共成员名称。类说明符通常被称为类定义。在看到类说明符的右花括号后，类即被视为已定义，尽管其成员函数通常尚未定义。可选的 attribute-specifier-seq 归属于类；此后，每当类被命名时，attribute-specifier-seq 中的属性都被视为类的属性。

3 如果类用 class-virt-specifier final 标记，并且它作为 base-clause（13 条款）中的 class-or-decltype 出现，则程序格式错误。每当 class-key 后跟 class-head-name、标识符 final 以及冒号或左花括号时，final 被解释为 class-virt-specifier。[Example:

```
struct A;
struct A final {}; // OK: definition of struct A.
// no value-initialization of variable final

struct X {
  struct C { constexpr operator int() { return 5; } };
  struct B final : C{}; // OK: definition of nested class B
}; // not declaration of a bit-field member final
— end example]
```

完整对象和类类型的成员子对象应具有非零大小。107) [Note: 类对象可以被赋值、作为参数传递给函数，并由函数返回（除了复制或移动受限的类的对象；参见 15.8）。其他合理的运算符，如相等比较，可以由用户定义；参见 16.5。—— end note]

联合体是用 class-key union 定义的类；它一次最多持有一个数据成员（12.3）。[Note: 类类型的聚集体在 11.6.1 中描述。—— end note]

平凡可复制类是一个类：

- 其中每个复制构造函数、移动构造函数、复制赋值运算符和移动赋值运算符（15.8, 10.5.3）要么被删除，要么是平凡的，
- 它至少有一个未删除的复制构造函数、移动构造函数、复制赋值运算符或移动赋值运算符，并且
- 它有一个平凡的、未删除的析构函数（15.4）。

平凡类是一个平凡可复制的类，并且具有一个或多个默认构造函数（15.1），所有默认构造函数要么是平凡的要么被删除，并且至少有一个未被删除。[Note: 特别是，平凡可复制类或平凡类没有虚函数或虚基类。—— end note]

如果类 S 满足以下条件，则它是标准布局类：

- 没有类型为非标准布局类（或此类类型的数组）或引用的非静态数据成员，
- 没有虚函数（13.3）和没有虚基类（13.1），
- 所有非静态数据成员具有相同的访问控制（14 条款），
- 没有非标准布局基类，
- 对于任何给定类型，最多有一个基类子对象，
- 类及其基类中的所有非静态数据成员和位域首先在同一个类中声明，并且
- 没有 M(S) 定义的类型集合中的元素作为基类。108)

M(X) 定义如下：

- 如果 X 是没有（可能继承的（13 条款））非静态数据成员的非联合体类类型，则集合 M(X) 为空。
- 如果 X 是第一个非静态数据成员类型为 X0（所述成员可以是匿名联合体）的非联合体类类型，则集合 M(X) 由 X0 和 M(X0) 的元素组成。
- 如果 X 是联合体类型，则集合 M(X) 是所有 M(Ui) 的并集以及包含所有 Ui 的集合，其中每个 Ui 是 X 的第 i 个非静态数据成员的类型。
- 如果 X 是元素类型为 Xe 的数组类型，则集合 M(X) 由 Xe 和 M(Xe) 的元素组成。
- 如果 X 是非类、非数组类型，则集合 M(X) 为空。

[Note: M(X) 是所有非基类子对象的类型集合，这些子对象在标准布局类中保证位于 X 的零偏移处。—— end note]

[Example:

```
struct B { int i; }; // standard-layout class
struct C : B { }; // standard-layout class
struct D : C { }; // standard-layout class
struct E : B { char : 4; }; // not a standard-layout class
```

基类子对象不受此限制。

这确保了属于同一最派生对象的两个具有相同类类型的子对象不会被分配到相同地址（6.10）。

