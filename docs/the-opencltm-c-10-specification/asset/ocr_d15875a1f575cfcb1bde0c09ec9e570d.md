```
//constructors:
constexpr constant_ptr() noexcept;
explicit constant_ptr(pointer p) noexcept;
constant_ptr(const constant_ptr &r) noexcept;
constant_ptr(constant_ptr&& r) noexcept;
constexpr constant_ptr(nullptr_t) noexcept;

//assignment:
constant_ptr& operator=(const constant_ptr& r) noexcept;
constant_ptr& operator=(constant_ptr&& r) noexcept;
constant_ptr& operator=(pointer r) noexcept;
constant_ptr& operator=(nullptr_t) noexcept;

//observers:
reference operator[](size_t pos) const noexcept;
pointer get() const noexcept;
explicit operator bool() const noexcept;

//modifiers:
pointer release() noexcept;
void reset(pointer p) noexcept;
void reset(nullptr_t p = nullptr) noexcept;
void swap(constant_ptr&& r) noexcept;

constant_ptr& operator++() noexcept;
constant_ptr operator++(int) noexcept;
constant_ptr& operator--() noexcept;
constant_ptr operator--(int) noexcept;
constant_ptr& operator+=(difference_type r) noexcept;
constant_ptr& operator-=(difference_type r) noexcept;
constant_ptr operator+(difference_type r) noexcept;
constant_ptr operator-(difference_type r) noexcept;
};

template<class T, class U>
bool operator==(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;
template<class T, class U>
bool operator!=(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;
template<class T, class U>
bool operator>(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<=(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;
template<class T, class U>
bool operator>=(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;

template<class T>
bool operator==(const constant_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator==(nullptr_t, const constant_ptr<T> &x) noexcept;
```

62