

```
[Example:
void mergeable(int x) {
  // These allocations are safe for merging:
  std::unique_ptr<char[]> a(new (std::nothrow) char[8]);
  std::unique_ptr<char[]> b(new (std::nothrow) char[8]);
  std::unique_ptr<char[]> c(new (std::nothrow) char[x]);
  g(a.get(), b.get(), c.get());
}

void unmergeable(int x) {
  std::unique_ptr<char[]> a(new char[8]);
  try {
    // Merging this allocation would change its catch handler.
    // unique_ptr<char[]> b(new char[x]);
  } catch (const std::bad_alloc& e) {
    std::cerr << "Allocation failed: " << e.what() << std::endl;
    throw;
  }
}
— end example]
```

11 当 new-expression 调用分配函数且该分配未被扩展时，new-expression 会将请求的空间大小作为类型 std::size_t 的第一个参数传递给分配函数。该参数不得小于正在创建的对象的大小；只有当对象是数组时，它才可能大于正在创建的对象的大小。对于 char 和 unsigned char 数组，new-expression 的结果与分配函数返回的地址之间的差值应为所创建数组大小不超过的任何对象类型的最严格基本对齐要求（3.11）的整数倍。[Note: 因为假设分配函数返回指向适合任何具有基本对齐的类型的对象的存储的指针，因此对数组分配开销的这一约束允许将字符数组分配为常见惯用法，以后将向其中放置其他类型的对象。— end note]

12 当 new-expression 调用分配函数且该分配已被扩展时，分配调用的 size 参数不得大于上述省略调用的大小之和，加上未扩展时扩展调用的大小，再加上在分配内存中对齐分配对象所需的任何填充。

13 new-placement 语法用于向分配函数提供额外参数；此类表达式称为 placement new-expression。

14 对通过组装参数列表创建的函数调用执行重载决议。第一个参数是请求的空间大小，类型为 std::size_t。如果分配对象的类型具有 new-extended 对齐，则下一个参数是该类型的对齐，类型为 std::align_val_t。如果使用 new-placement 语法，则其 expression-list 中的 initializer-clauses 为后续参数。如果未找到匹配函数且分配对象类型具有 new-extended 对齐，则从参数列表中删除对齐参数，并再次执行重载决议。

15 [Example:

- (15.1) — new T 将导致以下调用之一：
    operator new(sizeof(T))
    operator new(sizeof(T), std::align_val_t(alignof(T)))

- (15.2) — new(2,f) T 将导致以下调用之一：
    operator new(sizeof(T), 2, f)
    operator new(sizeof(T), std::align_val_t(alignof(T)), 2, f)

- — new T[5] 将导致以下调用之一：
    operator new[](sizeof(T) * 5 + x)
    operator new[]((sizeof(T)) * 5 + x, std::align_val_t(alignof(T)))

- — new(2, f) T[5] 将导致以下调用之一：
    operator new[](sizeof(T) * 5 + x, f)
    operator new[]((sizeof(T)) * 5 + x, std::align_val_t(alignof(T)), 2, f)

此处，每个 x 实例都是非负未指定值，表示数组分配开销；new-expression 的结果将从 operator new[] 返回的值偏移该量。此开销可应用于所有数组 new-expression，包括引用库函数 operator new[](std::size_t, void*) 和其他 placement 分配函数的表达式。开销量可能在每次 new 调用之间有所不同。— end example]

16 [Note: 除非分配函数具有非抛出异常规范（15.4），否则它通过抛出 std::bad_alloc 异常（3.7.4.1, Clause 15, 18.6.3.1）来指示分配存储失败；否则返回空指针。如果分配函数具有非抛出异常规范，它返回 null 以指示分配存储失败，否则返回非空指针。— end note] 如果分配函数是返回 null 的非分配形式（18.6.2.3），则行为未定义。否则，如果分配函数返回 null，则不执行初始化，不调用释放函数，且 new-expression 的值为 null。

17 [Note: 当分配函数返回非 null 值时，它必须是指向已为对象预留空间的存储块的指针。假设该存储块适当对齐且大小为请求的大小。如果对象是数组，则创建对象的地址不一定与该块的地址相同。— end note]

18 创建类型 T 对象的 new-expression 按以下方式初始化该对象：

- (18.1) — 如果省略 new-initializer，则对象默认初始化（8.6）。[Note: 如果未执行初始化，则对象具有不确定值。— end note]

- (18.2) — 否则，new-initializer 根据 8.6 的初始化规则解释为直接初始化。

19 分配函数的调用在 new-initializer 中表达式的求值之前排序。分配对象的初始化在 new-expression 的值计算之前排序。

20 如果 new-expression 创建类类型的对象或对象数组，则对分配函数、释放函数（12.5）和构造函数（12.1）进行访问和歧义控制。如果 new-expression 创建类类型对象的数组，则可能调用析构函数（12.4）。

21 如果上述对象初始化的任何部分80 通过抛出异常终止且能找到合适的释放函数，则调用释放函数来释放正在构造对象的内存，之后异常继续在 new-expression 的上下文中传播。如果找不到明确匹配的释放函数，传播异常不会导致释放对象的内存。[Note: 当调用的分配函数不分配内存时，这是适当的；否则，可能导致内存泄漏。— end note]

80) 这可能包括求值 new-initializer 和/或调用构造函数。

22 如果 new-expression 以一元 :: 运算符开头，则在全局作用域中查找释放函数的名称。否则，如果分配类型是类类型 T 或其数组，则在 T 的作用域中查找释放函数的名称。如果此查找未找到名称，或者分配类型不是类类型或其数组，则在全局作用域中查找释放函数的名称。

23 如果 placement 释放函数的声明具有相同数量的参数，并且在参数转换（8.3.5）后，除第一个参数外的所有参数类型都相同，则它与 placement 分配函数的声明匹配。如果查找找到单个匹配的释放函数，则将调用该函数；否则，不会调用任何释放函数。如果查找找到具有类型 std::size_t（3.7.4.2）参数的常规释放函数，并且该函数作为 placement 释放函数会被选为与分配函数匹配，则程序格式错误。对于非 placement 分配函数，使用常规释放函数查找来查找匹配的释放函数（5.3.5）[Example:

```
struct S {
  // Placement allocation function:
  static void* operator new(std::size_t, std::size_t);

  // Usual (non-placement) deallocation function:
  static void operator delete(void*, std::size_t);
};

S* p = new (0) S;   // ill-formed: non-placement deallocation function matches
                    // placement allocation function
```
```

— end example]

24 如果 new-expression 调用释放函数，它将分配函数调用返回的值作为类型 void* 的第一个参数传递。如果调用 placement 释放函数，则将传递与传递给 placement 分配函数相同的额外参数，即与 new-placement 语法指定的相同参数。如果实现被允许作为分配函数调用的一部分复制任何参数，则它被允许作为释放函数调用的一部分复制相同的原始值，或重用作为分配函数调用一部分制作的副本。如果在某处省略了副本，则在另一处不必省略。

## 5.3.5 Delete [expr.delete]

1 delete-expression 运算符销毁由 new-expression 创建的最派生对象（1.8）或数组。

```
delete-expression:
  :opt delete cast-expression
  :opt delete [ ] cast-expression
```

第一个备选用于非数组对象，第二个用于数组。每当 delete 关键字后紧跟空方括号时，应将其解释为第二个备选。81 操作数应为指向对象类型的指针或类类型。如果是类类型，操作数会被上下文隐式转换（Clause 4）为指向对象类型的指针。82 delete-expression 的结果类型为 void。

2 如果操作数具有类类型，则通过调用上述转换函数将操作数转换为指针类型，并将转换后的操作数用于替换原始操作数，用于本节的其余部分。在第一个备选（delete object）中，delete 的操作数值可以是空指针值、指向先前 new-expression 创建的非数组对象的指针，或指向表示此类对象基类的子对象（1.8）的指针（Clause 10）。否则，行为未定义。在第二个备选（delete array）中，delete 的操作数值可以是空指针值或来自先前数组 new-expression 的指针值。83 否则，行为未定义。[Note: 这

81) 如果 lambda 表达式用括号括起来，则具有由空方括号组成的 lambda-introducer 的 lambda 表达式可以跟在 delete 关键字后面。
82) 这意味着不能使用 void* 类型的指针删除对象，因为 void 不是对象类型。
83) 对于非零长度数组，这与指向该 new-expression 创建的数组第一个元素的指针相同。零长度数组没有第一个元素。

