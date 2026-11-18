

```cpp
long use_count() const noexcept;
bool unique() const noexcept;
explicit operator bool() const noexcept;
template<class Y> bool owner_before(shared_ptr<T> const& b) const;
template<class Y> bool owner_before(weak_ptr<T> const& b) const;
};
```

## 20.7.2.2.6 shared_ptr 创建

```cpp
template<class T, class... Args> shared_ptr<T> make_shared(Args&&... args);
template<class T, class A, class... Args>
shared_ptr<T> allocate_shared(const A& a, Args&&... args);
```

## 20.7.2.2.7 shared_ptr 比较

```cpp
template<class T, class U>
bool operator==(const shared_ptr<T>& a, const shared_ptr<U>& b) noexcept;
template<class T, class U>
bool operator!=(const shared_ptr<T>& a, const shared_ptr<U>& b) noexcept;
template <class T>
bool operator==(const shared_ptr<T>& a, nullptr_t) noexcept;
template <class T>
bool operator==(nullptr_t, const shared_ptr<T>& b) noexcept;
```

## 20.7.2.2.8 shared_ptr 特化算法

```cpp
template <class T> void swap(shared_ptr<T>& a, shared_ptr<T>& b) noexcept;
```

## 20.7.2.2.9 shared_ptr 强制类型转换

## § 20.7.2.2

```cpp
template<class T, class U>
shared_ptr<T> static_pointer_cast(const shared_ptr<U>& r) noexcept;
template<class T, class U>
shared_ptr<T> dynamic_pointer_cast(const shared_ptr<U>& r) noexcept;
template<class T, class U>
shared_ptr<T> const_pointer_cast(const shared_ptr<U>& r) noexcept;
// 20.7.2.2.10, shared_ptr get_deleter:
template<class D, class T> D* get_deleter(const shared_ptr<T>& p) noexcept;
// 20.7.2.2.11, shared_ptr I/O:
template<class E, class T, class Y>
basic_ostream<E, T>& operator<< (basic_ostream<E, T>& os, const shared_ptr<Y>& p);
} // namespace std
```

shared_ptr 的特化版本应当是 CopyConstructible、CopyAssignable 和 LessThanComparable，以便在标准容器中使用。shared_ptr 的特化版本应当可转换为 bool，以便在布尔表达式和条件声明中使用。shared_ptr 的模板参数 T 可以是不完全类型。

[ 示例:
if (shared_ptr<X> px = dynamic_pointer_cast<X>(py)) {
// 使用 px 做些什么
}
— 示例结束 ]

4 为确定数据竞争的存在，成员函数只应访问和修改 shared_ptr 和 weak_ptr 对象本身，而不应访问它们所引用的对象。use_count() 的变化不反映可能引入数据竞争的修改。

## 20.7.2.2.2 shared_ptr 构造函数

```cpp
constexpr shared_ptr() noexcept;
```

- 1 效果：构造一个空的 shared_ptr 对象。

- 2 后置条件：use_count() == 0 && get() == 0。

```cpp
template<class Y> explicit shared_ptr(Y* p);
```

- 3 要求：p 应可转换为 T*。Y 应为完整类型。表达式 delete p 应格式正确，具有明确定义的行为，且不得抛出异常。

- 4 效果：构造一个拥有指针 p 的 shared_ptr 对象。

- 5 后置条件：use_count() == 1 && get() == p。

- 6 抛出：bad_alloc，或在无法获得除内存以外的资源时抛出实现定义的异常。

- 7 异常安全：如果抛出异常，则调用 delete p。

```cpp
template<class Y, class D> shared_ptr(Y* p, D d);
template<class Y, class D, class A> shared_ptr(Y* p, D d, A a);
template <class D> shared_ptr(nullptr_t p, D d);
template <class D, class A> shared_ptr(nullptr_t p, D d, A a);
```

### § 20.7.2.2.1

要求：p 应可转换为 T*。D 应为 CopyConstructible。D 的拷贝构造函数和析构函数不得抛出异常。表达式 d(p) 应格式正确，具有明确定义的行为，且不得抛出异常。A 应为分配器（17.6.3.5）。A 的拷贝构造函数和析构函数不得抛出异常。效果：构造一个拥有对象 p 和删除器 d 的 shared_ptr 对象。第二个和第四个构造函数将使用 a 的副本分配内部使用的内存。后置条件：use_count() == 1 && get() == p。抛出：bad_alloc，或在无法获得除内存以外的资源时抛出实现定义的异常。异常安全：如果抛出异常，则调用 d(p)。

```cpp
template<class Y> shared_ptr(const shared_ptr<Y>& r, T* p) noexcept;
```

效果：构造一个存储 p 并与 r 共享所有权的 shared_ptr 实例。后置条件：get() == p && use_count() == r.use_count() [注意：为避免悬空指针的可能性，此构造函数的使用者必须确保 p 至少在 r 的所有权组被销毁前保持有效。— 结束注意] [注意：此构造函数允许创建带有非 NULL 存储指针的空 shared_ptr 实例。— 结束注意]

```cpp
shared_ptr(const shared_ptr& r) noexcept; template<class Y> shared_ptr(const shared_ptr<Y>&& r) noexcept;
```

要求：除非 Y* 可隐式转换为 T*，否则第二个构造函数不参与重载决议。效果：如果 r 为空，则构造一个空的 shared_ptr 对象；否则，构造一个与 r 共享所有权的 shared_ptr 对象。后置条件：get() == r.get() && use_count() == r.use_count()。

```cpp
shared_ptr(shared_ptr&& r) noexcept; template<class Y> shared_ptr(shared_ptr<Y>&& r) noexcept;
```

备注：除非 Y* 可转换为 T*，否则第二个构造函数不参与重载决议。效果：从 r 移动构造一个 shared_ptr 实例。后置条件：*this 应包含 r 的旧值。r 应为空。r.get() == 0。

```cpp
template<class Y> explicit shared_ptr(const weak_ptr<Y>& r);
```

要求：Y* 应可转换为 T*。效果：构造一个与 r 共享所有权并存储 r 中指针副本的 shared_ptr 对象。后置条件：use_count() == r.use_count()。抛出：当 r.expired() 时抛出 bad_weak_ptr。异常安全：如果抛出异常，构造函数无效。

```cpp
template<class Y> shared_ptr(auto_ptr<Y>&& r);
```

### § 20.7.2.2.1

