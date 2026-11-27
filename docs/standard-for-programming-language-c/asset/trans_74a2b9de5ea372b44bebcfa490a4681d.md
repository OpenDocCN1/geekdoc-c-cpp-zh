

```cpp
void uninitialized_fill(ExecutionPolicy&& exec, // see 25.4.5
ForwardIterator first, ForwardIterator last,
const T& x);
template <class ForwardIterator, class Size, class T>
ForwardIterator uninitialized_fill_n(ForwardIterator first, Size n, const T& x);
template <class ExecutionPolicy, class ForwardIterator, class Size, class T>
ForwardIterator uninitialized_fill_n(ExecutionPolicy&& exec, // see 25.4.5
ForwardIterator first, Size n, const T& x);
template <class T>
void destroy_at(T* location);
template <class ForwardIterator>
void destroy(ForwardIterator first, ForwardIterator last);
template <class ExecutionPolicy, class ForwardIterator>
void destroy(ExecutionPolicy&& exec, // see 25.4.5
ForwardIterator first, ForwardIterator last);
template <class ForwardIterator, class Size>
ForwardIterator destroy_n(ForwardIterator first, Size n);
template <class ExecutionPolicy, class ForwardIterator, class Size>
ForwardIterator destroy_n(ExecutionPolicy&& exec, // see 25.4.5
ForwardIterator first, Size n);
```

```cpp
// 20.10.11, class template unique_ptr
template <class T> struct default_delete;
template <class T> struct default_delete<T[]>;
template <class T, class D = default_delete<T>> class unique_ptr;
template <class T, class D = default_delete<T[]>> class unique_ptr<T[], D>;
template <class T, class ... Args> unique_ptr<T> make_unique(Args&&... args);
template <class T> unique_ptr<T> make_unique(size_t n);
template <class T, class ... Args> unspecified make_unique(Args&&...) = delete;
template <class T, class D> void swap(unique_ptr<T, D>& x, unique_ptr<T, D>& y) noexcept;
```

```cpp
template <class T1, class D1, class T2, class D2>
bool operator==(const unique_ptr<T1, D1>& x, const unique_ptr<T2, D2>& y);
template <class T1, class D1, class T2, class D2>
bool operator!=(const unique_ptr<T1, D1>& x, const unique_ptr<T2, D2>& y);
template <class T1, class D1, class T2, class D2>
bool operator<(const unique_ptr<T1, D1>& x, const unique_ptr<T2, D2>& y);
template <class T1, class D1, class T2, class D2>
bool operator>(const unique_ptr<T1, D1>& x, const unique_ptr<T2, D2>& y);
template <class T1, class D1, class T2, class D2>
bool operator<=(const unique_ptr<T1, D1>& x, const unique_ptr<T2, D2>& y);
template <class T1, class D1, class T2, class D2>
bool operator>=(const unique_ptr<T1, D1>& x, const unique_ptr<T2, D2>& y);
```

```cpp
template <class T, class D>
bool operator==(const unique_ptr<T, D>& x, nullptr_t) noexcept;
template <class T, class D>
bool operator==(nullptr_t, const unique_ptr<T, D>& x) noexcept;
template <class T, class D>
bool operator!=(const unique_ptr<T, D>& x, nullptr_t) noexcept;
template <class T, class D>
bool operator!=(nullptr_t, const unique_ptr<T, D>& x) noexcept;
template <class T, class D>
bool operator<(const unique_ptr<T, D>& x, nullptr_t) noexcept;
template <class T, class D>
bool operator<(nullptr_t, const unique_ptr<T, D>& x) noexcept;
template <class T, class D>
bool operator>(const unique_ptr<T, D>& x, nullptr_t) noexcept;
template <class T, class D>
bool operator>(nullptr_t, const unique_ptr<T, D>& x) noexcept;
template <class T, class D>
bool operator<=(const unique_ptr<T, D>& x, nullptr_t) noexcept;
template <class T, class D>
bool operator<=(nullptr_t, const unique_ptr<T, D>& y) noexcept;
template <class T, class D>
bool operator>(const unique_ptr<T, D>& x, nullptr_t) noexcept;
template <class T, class D>
bool operator>(nullptr_t, const unique_ptr<T, D>& y) noexcept;
template <class T, class D>
bool operator>=(const unique_ptr<T, D>& x, nullptr_t) noexcept;
template <class T, class D>
bool operator>=(nullptr_t, const unique_ptr<T, D>& y) noexcept;
```

### 20.11.2.1, 类 bad_weak_ptr

```cpp
class bad_weak_ptr;
```

### 20.11.2.2, 类模板 shared_ptr

```cpp
template<class T> class shared_ptr;
```

### 20.11.2.2.6, shared_ptr 创建

```cpp
template<class T, class... Args>
shared_ptr<T> make_shared(Args&&... args);
template<class T, class A, class... Args>
shared_ptr<T> allocate_shared(const A& a, Args&&... args);
```

### 20.11.2.2.7, shared_ptr 比较

```cpp
template <class T, class U>
bool operator==(const shared_ptr<T>& a, const shared_ptr<U>& b) noexcept;
template <class T, class U>
bool operator!=(const shared_ptr<T>& a, const shared_ptr<U>& b) noexcept;
template <class T, class U>
bool operator<(const shared_ptr<T>& a, const shared_ptr<U>& b) noexcept;
template <class T, class U>
bool operator>(const shared_ptr<T>& a, const shared_ptr<U>& b) noexcept;
template <class T, class U>
bool operator<=(const shared_ptr<T>& a, const shared_ptr<U>& b) noexcept;
template <class T, class U>
bool operator>=(const shared_ptr<T>& a, const shared_ptr<U>& b) noexcept;

template <class T>
bool operator==(const shared_ptr<T>& x, nullptr_t) noexcept;
template <class T>
bool operator==(nullptr_t, const shared_ptr<T>& y) noexcept;
template <class T>
bool operator!=(const shared_ptr<T>& x, nullptr_t) noexcept;
template <class T>
bool operator!=(nullptr_t, const shared_ptr<T>& y) noexcept;
template <class T>
bool operator<(const shared_ptr<T>& x, nullptr_t) noexcept;
template <class T>
bool operator<(nullptr_t, const shared_ptr<T>& y) noexcept;
template <class T>
bool operator>(const shared_ptr<T>& x, nullptr_t) noexcept;
template <class T>
bool operator>(nullptr_t, const shared_ptr<T>& y) noexcept;
template <class T>
bool operator<=(const shared_ptr<T>& x, nullptr_t) noexcept;
template <class T>
bool operator<=(nullptr_t, const shared_ptr<T>& y) noexcept;
template <class T>
bool operator>=(const shared_ptr<T>& x, nullptr_t) noexcept;
template <class T>
bool operator>=(nullptr_t, const shared_ptr<T>& y) noexcept;
```

### 20.11.2.2.8, shared_ptr 特化算法

```cpp
template <class T>
void swap(shared_ptr<T>& a, shared_ptr<T>& b) noexcept;
```

### 20.11.2.2.9, shared_ptr 强制转换

```cpp
template <class T, class U>
shared_ptr<T> static_pointer_cast(const shared_ptr<U>& r) noexcept;
template <class T, class U>
shared_ptr<T> dynamic_pointer_cast(const shared_ptr<U>& r) noexcept;
template <class T, class U>
shared_ptr<T> const_pointer_cast(const shared_ptr<U>& r) noexcept;
shared_ptr<T> const_pointer_cast(const shared_ptr<T>& r) noexcept;
```

### 20.11.2.2.10, shared_ptr 获取删除器

```cpp
template <class D, class T>
D* get_deleter(const shared_ptr<T>& p) noexcept;
```

### 20.11.2.2.11, shared_ptr 输入/输出

```cpp
template <class E, class T, class Y>
basic_ostream<E, T>& operator<< (basic_ostream<E, T>& os, const shared_ptr<Y>& p);
```

### 20.11.2.3, 类模板 weak_ptr

```cpp
template <class T> class weak_ptr;
```

### 20.11.2.3.6, weak_ptr 特化算法

```cpp
template <class T> void swap(weak_ptr<T>& a, weak_ptr<T>& b) noexcept;
```

### 20.11.2.4, 类模板 owner_less

```cpp
template <class T = void> struct owner_less;
```

### 20.11.2.5, 类模板 enable_shared_from_this

```cpp
template <class T> class enable_shared_from_this;
```

### 20.11.2.6, shared_ptr 原子访问

```cpp
template <class T>
bool atomic_is_lock_free(const shared_ptr<T>* p);
template <class T>
shared_ptr<T> atomic_load(const shared_ptr<T>* p);
template <class T>
shared_ptr<T> atomic_load_explicit(const shared_ptr<T>* p, memory_order mo);
template <class T>
void atomic_store(shared_ptr<T>* p, shared_ptr<T> r);
```

