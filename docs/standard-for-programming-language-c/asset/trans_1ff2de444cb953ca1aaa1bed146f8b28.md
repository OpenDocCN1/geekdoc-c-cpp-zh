

## 20.11.2.2.1 shared_ptr 构造函数 [util.smartptr.shared.const]

在下面的构造函数定义中，对于类型 Y* 的指针 p，启用 shared_from_this 与 p，意味着如果 Y 有一个明确且可访问的基类，该基类是 enable_shared_from_this (20.11.2.5) 的特化，则 remove_cv_t<Y>* 应能隐式转换为 T*，并且构造函数计算语句 (20.11.2.5)。

```
if (p == nullptr && p->weak_this.expired())
    p->weak_this = shared_ptr<remove_cv_t<Y>>(*this, const_cast<remove_cv_t<Y>*>(p));
```

对 weak_ptr 成员的赋值不是原子的，并与对同一对象的任何潜在并发访问冲突 (1.10)。

```
constexpr shared_ptr() noexcept;
```

- Effects: 构造一个空的 shared_ptr 对象。
- Postconditions: use_count() == 0 && get() == nullptr。

```
template<class Y> explicit shared_ptr(Y* p);
```

- Requires: Y 应为完整类型。当 T 是数组类型时，表达式 delete[] p，或者当 T 不是数组类型时，表达式 delete p，应格式正确，具有定义良好的行为，并且不应抛出异常。当 T 是 U[] 时，Y(*)[N] 应能转换为 T*；当 T 是 U[] 时，Y(*)() 应能转换为 T*；否则，Y* 应能转换为 T*。
- Effects: 当 T 不是数组类型时，构造一个拥有指针 p 的 shared_ptr 对象。否则，构造一个拥有 p 和一个调用 delete[] p 的未指定类型删除器的 shared_ptr。当 T 不是数组类型时，启用 shared_from_this 与 p。如果抛出异常，当 T 不是数组类型时调用 delete p，否则调用 delete[] p。
- Postconditions: use_count() == 1 && get() == p。
- Throws: bad_alloc，或者当无法获得除内存以外的资源时的实现定义异常。

```
template<class Y, class D> shared_ptr(Y* p, D d);
template<class Y, class D, class A> shared_ptr(Y* p, D d, const A& a);
template<class D> shared_ptr(nullptr_t p, D d);
template<class D, class A> shared_ptr(nullptr_t p, D d, A a);
```

- Requires: D 应为可拷贝构造的，且该构造不应抛出异常。D 的析构函数不应抛出异常。表达式 d(p) 应格式正确，具有定义良好的行为，并且不应抛出异常。A 应为一个分配器 (17.5.3.5)。A 的拷贝构造函数和析构函数不应抛出异常。当 T 是 U[] 时，Y(*)[N] 应能转换为 T*；当 T 是 U[] 时，Y(*)() 应能转换为 T*；否则，Y* 应能转换为 T*。
- Effects: 构造一个拥有对象 p 和删除器 d 的 shared_ptr 对象。当 T 不是数组类型时，第一个和第二个构造函数启用 shared_from_this 与 p。第二个和第四个构造函数应使用 a 的副本分配内部使用的内存。如果抛出异常，则调用 d(p)。
- Postconditions: use_count() == 1 && get() == p。
- Throws: bad_alloc，或者当无法获得除内存以外的资源时的实现定义异常。

```
template<class Y> shared_ptr(const shared_ptr<Y>& r, element_type* p) noexcept;
```

- Effects: 构造一个存储 p 并与 r 共享所有权的 shared_ptr 实例。
- Postconditions: get() == p && use_count() == r.use_count()。

[ Note: 为避免悬空指针的可能性，此构造函数的使用者必须确保 p 至少在 r 的所有权组被销毁之前保持有效。— end note ] [ Note: 此构造函数允许创建一个带有非空存储指针的空 shared_ptr 实例。— end note ]

```
shared_ptr(const shared_ptr& r) noexcept;
template<class Y> shared_ptr(const shared_ptr<Y>& r) noexcept;
```

Remarks: 除非 Y* 与 T* 兼容，否则第二个构造函数不应参与重载决议。Effects: 如果 r 为空，构造一个空的 shared_ptr 对象；否则，构造一个与 r 共享所有权的 shared_ptr 对象。Postconditions: get() == r.get() && use_count() == r.use_count()。

```
shared_ptr(shared_ptr&& r) noexcept;
template<class Y> shared_ptr(shared_ptr<Y>&& r) noexcept;
```

Remarks: 除非 Y* 与 T* 兼容，否则第二个构造函数不应参与重载决议。Effects: 从 r 移动构造一个 shared_ptr 实例。Postconditions: *this 应包含 r 的旧值。r 应为空。r.get() == nullptr。

```
template<class Y> explicit shared_ptr(const weak_ptr<Y>& r);
```

Requires: Y* 应与 T* 兼容。Effects: 构造一个与 r 共享所有权并存储 r 中指针副本的 shared_ptr 对象。如果抛出异常，构造函数无效。Postconditions: use_count() == r.use_count()。Throws: 当 r.expired() 时抛出 bad_weak_ptr。

```
template<class Y, class D> shared_ptr(unique_ptr<Y, D>&& r);
```

Remarks: 除非 Y* 与 T* 兼容且 unique_ptr<Y, D>::pointer 能转换为 element_type*，否则此构造函数不应参与重载决议。Effects: 如果 r.get() == nullptr，等效于 shared_ptr()。否则，如果 D 不是引用类型，等效于 shared_ptr(r.release(), r.get_deleter())。否则，等效于 shared_ptr(r.release(), ref(r.get_deleter()))。如果抛出异常，构造函数无效。

## 20.11.2.2.2 shared_ptr 析构函数 [util.smartptr.shared.dest]

```
~shared_ptr();
```

- Effects: — 如果 *this 为空或与另一个 shared_ptr 实例共享所有权 (use_count() > 1)，则无效果。— 否则，如果 *this 拥有一个对象 p 和一个删除器 d，则调用 d(p)。— 否则，*this 拥有一个指针 p，并调用 delete p。

[ Note: 由于 *this 的销毁使得与 *this 共享所有权的实例数量减一，在 *this 被销毁后，所有曾与 *this 共享所有权的 shared_ptr 实例将报告比之前值少一的 use_count()。— end note ]

## 20.11.2.2.3 shared_ptr 赋值 [util.smartptr.shared.assign]

```
shared_ptr& operator=(const shared_ptr& r) noexcept;
template<class Y> shared_ptr& operator=(shared_ptr<Y>&& r) noexcept;
```

- Effects: 等效于 shared_ptr(r).swap(*this)。
- Returns: *this。
- [Note: 由临时对象构造和销毁引起的引用计数更新不是可观察的副作用，因此实现可以通过不同方式满足效果（及隐含保证），而无需创建临时对象。特别是，在示例中：
```
shared_ptr<int> p(new int);
shared_ptr<void> q(p);
p = p;
q = p;
```
两次赋值都可能是空操作。— end note]

```
shared_ptr& operator=(shared_ptr&& r) noexcept;
template<class Y> shared_ptr& operator=(shared_ptr<Y>&& r) noexcept;
```

- Effects: 等效于 shared_ptr(std::move(r)).swap(*this)。
- Returns: *this。

```
template <class Y, class D> shared_ptr& operator=(unique_ptr<Y, D>&& r);
```

- Effects: 等效于 shared_ptr(std::move(r)).swap(*this)。
- Returns: *this。

## 20.11.2.2.4 shared_ptr 修改器 [util.smartptr.shared.mod]

```
void swap(shared_ptr& r) noexcept;
```

- Effects: 交换 *this 和 r 的内容。

```
void reset() noexcept;
```

- Effects: 等效于 shared_ptr().swap(*this)。

```
template<class Y> void reset(Y* p);
```

- Effects: 等效于 shared_ptr(p).swap(*this)。

```
template<class Y, class D> void reset(Y* p, D d);
```

- Effects: 等效于 shared_ptr(p, d).swap(*this)。

```
template<class Y, class D, class A> void reset(Y* p, D d, A a);
```

- Effects: 等效于 shared_ptr(p, d, a).swap(*this)。

## 20.11.2.2.5 shared_ptr 观察者 [util.smartptr.shared.obs]

```
element_type* get() const noexcept;
```

- Returns: 存储的指针。

```
T& operator*() const noexcept;
```

- Requires: get() != 0。
- Returns: *get()。
- Remarks: 当 T 是数组类型或 cv void 时，未指定是否声明此成员函数。如果声明了，则未指定其返回类型是什么，但该函数的声明（虽然不一定是定义）应格式正确。

```
T* operator->() const noexcept;
```

- Requires: get() != 0。
- Returns: get()。
- Remarks: 当 T 是数组类型时，未指定是否声明此成员函数。如果声明了，则未指定其返回类型是什么，但该函数的声明（虽然不一定是定义）应格式正确。

```
element_type& operator[](ptrdiff_t i) const;
```

- Requires: get() != 0 && i >= 0。如果 T 是 U[N]，则 i < N。
- Returns: get()[i]。
- Remarks: 当 T 不是数组类型时，未指定是否声明此成员函数。如果声明了，则未指定其返回类型是什么，但该函数的声明（虽然不一定是定义）应格式正确。
- Throws: 无。

```
long use_count() const noexcept;
```

- Returns: 与 *this 共享所有权的 shared_ptr 对象的数量（包括 *this 本身），或者当 *this 为空时为 0。
- Synchronization: 无。
- [ Note: get() == nullptr 不意味着 use_count() 有特定的返回值。— end note ]
- [ Note: weak_ptr<T>::lock() 可能影响 use_count() 的返回值。— end note ]
- [ Note: 当多个线程可能影响 use_count() 的返回值时，结果应被视为近似值。特别是，use_count() == 1 不意味着通过先前销毁的 shared_ptr 的访问在任何意义上都已完成。— end note ]

```
explicit operator bool() const noexcept;
```

- Returns: get() != 0。

```
template<class U> bool owner_before(const shared_ptr<T>& b) const;
template<class U> bool owner_before(const weak_ptr<T>& b) const;
```

- Returns: 一个未指定的值，使得
  - x.owner_before(y) 定义了 25.7 中定义的严格弱序；
  - 在 owner_before 定义的等价关系下，!a.owner_before(b) && !b.owner_before(a)，两个 shared_ptr 或 weak_ptr 实例当且仅当它们共享所有权或都为空时等价。

## 20.11.2.2.6 shared_ptr 创建 [util.smartptr.shared.create]

```
template<class T, class... Args>
  shared_ptr<T> make_shared(Args&&... args);
template<class T, class A, class... Args>
  shared_ptr<T> allocate_shared(const A& a, Args&&... args);
```

- Requires: 表达式 new (pv) T(std::forward<Args>(args)...)，其中 pv 类型为 void* 并指向适合存放类型 T 对象的存储，应格式正确。A 应为一个分配器 (17.5.3.5)。A 的拷贝构造函数和析构函数不应抛出异常。

