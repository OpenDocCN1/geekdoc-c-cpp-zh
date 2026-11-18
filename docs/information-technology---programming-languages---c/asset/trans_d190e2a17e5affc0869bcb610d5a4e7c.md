

前置条件：D 应满足 DefaultConstructible（表 19）的要求，且构造不得抛出异常。

影响：构造一个拥有 p 的 unique_ptr，使用 p 初始化存储的指针，并对存储的删除器进行值初始化。

后条件：get() == p。get_deleter() 返回对存储删除器的引用。

备注：如果以指针类型或引用类型作为模板参数 D 实例化此构造函数，则程序形式不正确。

```
unique_ptr(pointer p, see below d1) noexcept;
unique_ptr(pointer p, see below d2) noexcept;
```

这些构造函数的签名取决于 D 是否为引用类型。如果 D 为非引用类型 A，则签名如下：

```
unique_ptr(pointer p, const A& d);
unique_ptr(pointer p, A&& d);
```

如果 D 为左值引用类型 A&，则签名如下：

```
unique_ptr(pointer p, A& d);
unique_ptr(pointer p, A&& d);
```

如果 D 为左值引用类型 const A&，则签名如下：

```
unique_ptr(pointer p, const A& d);
unique_ptr(pointer p, const A&& d);
```

前置条件：
- 如果 D 不是左值引用类型，则
  - 如果 d 是左值或 const 右值，则将选择此对中的第一个构造函数。D 应满足 CopyConstructible（表 21）的要求，且 D 的拷贝构造函数不得抛出异常。此 unique_ptr 将持有 d 的副本。
  - 否则，d 是非 const 右值，并将选择此对中的第二个构造函数。D 应满足 MoveConstructible（表 20）的要求，且 D 的移动构造函数不得抛出异常。此 unique_ptr 将持有从 d 移动构造的值。
- 否则 D 是左值引用类型。d 应与其中一个构造函数引用兼容。如果 d 是右值，它将绑定到此对中的第二个构造函数，且程序形式不正确。[注：诊断可通过 static_assert 实现，以确保 D 不是引用类型。—— 注结束] 否则 d 是左值，并将绑定到此对中的第一个构造函数。D 引用的类型无需是 CopyConstructible 或 MoveConstructible。此 unique_ptr 将持有引用左值 d 的 D。[注：D 不能是右值引用类型。—— 注结束]

影响：构造一个拥有 p 的 unique_ptr 对象，使用 p 初始化存储的指针，并如上所述初始化删除器。

后条件：get() == p。get_deleter() 返回对存储删除器的引用。如果 D 是引用类型，则 get_deleter() 返回对左值 d 的引用。

[ 示例：

### § 20.7.1.2.1

```
D d;
unique_ptr<int, D> p1(new int, D()); // D must be MoveConstructible
unique_ptr<int, D> p2(new int, d);   // D must be CopyConstructible
unique_ptr<int, D&> p3(new int, d);  // p3 holds a reference to d
unique_ptr<int, const D&> p4(new int, D()); // error: value deleter object combined
                                              // with reference deleter type
```

— 示例结束]

```
unique_ptr(unique_ptr&& u) noexcept;
```

15 前置条件：如果 D 不是引用类型，D 应满足 MoveConstructible（表 20）的要求。从类型 D 的右值构造删除器不得抛出异常。

16 影响：通过从 u 向 *this 转移所有权来构造 unique_ptr。如果 D 是引用类型，此删除器从 u 的删除器拷贝构造；否则，此删除器从 u 的删除器移动构造。[注：删除器构造函数可使用 std::forward<D> 实现。—— 注结束]

17 后条件：get() 返回构造前 u.get() 产生的值。get_deleter() 返回对从 u.get_deleter() 构造的存储删除器的引用。如果 D 是引用类型，则 get_deleter() 和 u.get_deleter() 都引用同一个左值删除器。

```
template <class U, class E> unique_ptr(unique_ptr<U, E>&& u) noexcept;
```

18 前置条件：如果 E 不是引用类型，从类型 E 的右值构造删除器应形式正确且不得抛出异常。否则，E 是引用类型，从类型 E 的值构造删除器应形式正确且不得抛出异常。

19 备注：除非满足以下条件，否则此构造函数不得参与重载决议：
- unique_ptr<T, E&>::pointer 可隐式转换为 pointer，
- U 不是数组类型，且
- 要么 D 是引用类型且 E 与 D 为同一类型，要么 D 不是引用类型且 E 可隐式转换为 D。

20 影响：通过从 u 向 *this 转移所有权来构造 unique_ptr。如果 E 是引用类型，此删除器从 u 的删除器拷贝构造；否则，此删除器从 u 的删除器移动构造。[注：删除器构造函数可使用 std::forward<E> 实现。—— 注结束]

21 后条件：get() 返回构造前 u.get() 产生的值。get_deleter() 返回对从 u.get_deleter() 构造的存储删除器的引用。

```
template <class U> unique_ptr(auto_ptr<U>&& u) noexcept;
```

22 影响：构造 unique_ptr 对象，使用 u.release() 初始化存储的指针，并对存储的删除器进行值初始化。

23 后条件：get() 返回构造前 u.get() 产生的值。u.get() == nullptr。get_deleter() 返回对存储删除器的引用。

24 备注：除非 U* 可隐式转换为 T* 且 D 与 default_delete<T> 为同一类型，否则此构造函数不得参与重载决议。

### 20.7.1.2.2 unique_ptr 析构函数 [unique.ptr.single.dtor]

```
[unique.ptr.single.dtor]
```

```
~unique_ptr();
```

§ 20.7.1.2.2

前置条件：表达式 `get_deleter()(get())` 应形式正确，具有明确定义的行为，且不得抛出异常。[注：使用 `default_delete` 要求 T 为完整类型。—— 注结束]

影响：如果 `get() == nullptr` 则无影响。否则执行 `get_deleter()(get())`。

### 20.7.1.2.3 unique_ptr 赋值 [unique.ptr.single.asgn]

```
unique_ptr& operator=(unique_ptr&& u) noexcept;
```

- 1. 前置条件：如果 D 不是引用类型，D 应满足 MoveAssignable（表 22）的要求，且从类型 D 的右值对删除器进行赋值不得抛出异常。否则，D 是引用类型；`remove_reference<D>::type` 应满足 CopyAssignable 要求，且从类型 D 的左值对删除器进行赋值不得抛出异常。
- 2. 影响：仿佛通过调用 `reset(u.release())` 然后从 `std::forward<D>(u.get_deleter())` 进行赋值，将所有权从 u 转移到 *this。
- 3. 返回：*this。

```
template<class U, class E> unique_ptr operator=(unique_ptr<U, E>&& u) noexcept;
```

- 4. 前置条件：如果 E 不是引用类型，从类型 E 的右值对删除器进行赋值应形式正确且不得抛出异常。否则，E 是引用类型，从类型 E 的左值对删除器进行赋值应形式正确且不得抛出异常。
- 5. 备注：除非满足以下条件，否则此运算符不得参与重载决议：
  - `unique_ptr<U, E>::pointer` 可隐式转换为 pointer，且
  - U 不是数组类型。
- 6. 影响：仿佛通过调用 `reset(u.release())` 然后从 `std::forward<D>(u.get_deleter())` 进行赋值，将所有权从 u 转移到 *this。
- 7. 返回：*this。

```
unique_ptr& operator=(nullptr_t) noexcept;
```

- 8. 影响：reset()。
- 9. 后条件：`get() == nullptr`
- 10. 返回：*this。

### 20.7.1.2.4 unique_ptr 观察器 [unique.ptr.single.observers]

```
typename add_lvalue_reference<T>::type operator*() const;
```

- 1. 前置条件：`get() != nullptr`。
- 2. 返回：*get()。

```
pointer operator->() const noexcept;
```

- 3. 前置条件：`get() != nullptr`。
- 4. 返回：`get()`。
- 5. 注：使用通常要求 T 为完整类型。

pointer get() const noexcept;

返回：存储的指针。

deleter_type& get_deleter() noexcept;
const deleter_type& get_deleter() const noexcept;

返回：对存储删除器的引用。

explicit operator bool() const noexcept;

返回：get() != nullptr。

### 20.7.1.2.5 unique_ptr 修改器 [unique.ptr.single.modifiers]

pointer release() noexcept;

- 1 后条件：get() == nullptr。
- 2 返回：调用 release 开始时 get() 所持有的值。

void reset(pointer p = pointer()) noexcept;

- 3 前置条件：表达式 get_deleter()(get()) 应形式正确，具有明确定义的行为，且不得抛出异常。
- 4 影响：将 p 赋给存储的指针，然后如果存储指针的旧值 old_p 不等于 nullptr，则调用 get_deleter()(old_p)。[ 注：这些操作的顺序很重要，因为调用 get_deleter() 可能会销毁 *this。—— 注结束 ]
- 5 后条件：get() == p。[ 注：如果调用 get_deleter() 销毁了 *this，则后条件不成立，因为 this->get() 不再是有效表达式。—— 注结束 ]

void swap(unique_ptr& u) noexcept;

- 6 前置条件：get_deleter() 应可交换（17.6.3.2）且在 swap 下不得抛出异常。
- 7 影响：对 *this 和 u 的存储指针及存储删除器调用 swap。

### 20.7.1.3 具有运行时长度的数组对象的 unique_ptr [unique.ptr.runtime]

```
namespace std {
template <class T, class D> class unique_ptr<T[], D> {
public:
typedef ... see below;
typedef T element_type;
typedef D deleter_type;

// 20.7.1.3.1, constructors:
constexpr unique_ptr() noexcept;
explicit unique_ptr(pointer p) noexcept;
unique_ptr(pointer p, see below d) noexcept;
unique_ptr(unique_ptr&& u) noexcept;
unique_ptr(unique_ptr&& u) noexcept;
constexpr unique_ptr(nullptr_t) : unique_ptr() { }

// destructor
~unique_ptr();
}
```

