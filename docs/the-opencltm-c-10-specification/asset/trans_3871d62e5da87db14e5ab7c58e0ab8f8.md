
```cpp
add_lvalue_reference_t<add_local_t<T>> operator*() const noexcept;
pointer operator->() const noexcept;
pointer get() const noexcept;
explicit operator bool() const noexcept;

//modifiers:
pointer release() noexcept;
void reset(pointer p = pointer()) noexcept;
void swap(local_ptr& r) noexcept;

local_ptr &operator++() noexcept;
local_ptr operator++(int) noexcept;
local_ptr &operator--() noexcept;
local_ptr operator--(int) noexcept;
local_ptr &operator+=(difference_type r) noexcept;
local_ptr &operator-=(difference_type r) noexcept;
local_ptr operator+(difference_type r) noexcept;
local_ptr operator-(difference_type r) noexcept;
};

template <class T> class local_ptr<T[]>
{
public:
  //types:
  typedef T element_type;
  typedef ptrdiff_t difference_type;
  typedef add_local_t<T>& reference;
  typedef const add_local_t<T>& const_reference;
  typedef add_local_t<T>* pointer;
  typedef const add_local_t<T>* const_pointer;

  //constructors:
  constexpr local_ptr() noexcept;
  explicit local_ptr(pointer p) noexcept;
  local_ptr(const local_ptr& r) noexcept;
  local_ptr(local_ptr&& r) noexcept;
  constexpr local_ptr(nullptr_t) noexcept;

  //assignment:
  local_ptr& operator=(const local_ptr& r) noexcept;
  local_ptr& operator=(local_ptr&& r) noexcept;
  local_ptr& operator=(pointer r) noexcept;
  local_ptr& operator=(nullptr_t) noexcept;

  //observers:
  reference operator[](size_t pos) const noexcept;
  pointer get() const noexcept;
  explicit operator bool() const noexcept;

  //modifiers:
  pointer release() noexcept;
  void reset(pointer p) noexcept;
  void reset(nullptr_t p = nullptr) noexcept;
  void swap(local_ptr& r) noexcept;

  local_ptr& operator++() noexcept;
  local_ptr operator++(int) noexcept;
  local_ptr& operator--() noexcept;
  local_ptr operator--(int) noexcept;
  local_ptr& operator+=(difference_type r) noexcept;
  local_ptr& operator-=(difference_type r) noexcept;
  local_ptr operator+(difference_type r) noexcept;
  local_ptr operator-(difference_type r) noexcept;

};

template<class T, class U>
bool operator==(const local_ptr<T>& a, const local_ptr<U>& b) noexcept;
template<class T, class U>
bool operator!=(const local_ptr<T>& a, const local_ptr<U>& b) noexcept;
template<class T, class U>
bool operator<(const local_ptr<T>& a, const local_ptr<U>& b) noexcept;
template<class T, class U>
bool operator>(const local_ptr<T>& a, const local_ptr<U>& b) noexcept;
template<class T, class U>
bool operator<=(const local_ptr<T>& a, const local_ptr<U>& b) noexcept;
template<class T, class U>
bool operator>=(const local_ptr<T>& a, const local_ptr<U>& b) noexcept;

template<class T>
bool operator==(const local_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator==(nullptr_t, const local_ptr<T>& x) noexcept;
template<class T>
bool operator!=(const local_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator!=(nullptr_t, const local_ptr<T>& x) noexcept;
template<class T>
bool operator<(const local_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator<(nullptr_t, const local_ptr<T>& x) noexcept;
template<class T>
bool operator>(const local_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator>(nullptr_t, const local_ptr<T>& x) noexcept;
template<class T>
bool operator<=(const local_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator<=(nullptr_t, const local_ptr<T>& x) noexcept;
template<class T>
bool operator>=(const local_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator>=(nullptr_t, const local_ptr<T>& x) noexcept;

template<class T>
void swap(local_ptr<T>& a, local_ptr<T>& b) noexcept;

}
```

## **private_ptr 类**

```cpp
namespace cl
{
template <class T> class private_ptr
{
public:
    //types:
    typedef T element_type;
    typedef ptrdiff_t difference_type;
    typedef add_private_t<T>& reference;
    typedef const add_private_t<T>& const_reference;
    typedef add_private_t<T>* pointer;
    typedef const add_private_t<T>* const_pointer;

    //constructors:
    constexpr private_ptr() noexcept;
    explicit private_ptr(pointer p) noexcept;
    private_ptr(const private_ptr &r) noexcept;
    private_ptr(private_ptr &&r) noexcept;
    constexpr private_ptr(nullptr_t) noexcept;

    //assignment:
    private_ptr &operator=(const private_ptr &r) noexcept;
    private_ptr &operator=(private_ptr &&r) noexcept;
    private_ptr &operator=(pointer r) noexcept;
    private_ptr &operator=(nullptr_t) noexcept;

    //observers:
    add_lvalue_reference_t<add_private_t<T>> operator*() const noexcept;
    pointer operator->() const noexcept;
    pointer get() const noexcept;
    explicit operator bool() const noexcept;

    //modifiers:
    pointer release() noexcept;
    void reset(pointer p = pointer()) noexcept;
    void swap(private_ptr& r) noexcept;

    private_ptr &operator++() noexcept;
    private_ptr operator++(int) noexcept;
    private_ptr &operator--() noexcept;
    private_ptr operator--(int) noexcept;
    private_ptr &operator+=(difference_type r) noexcept;
    private_ptr &operator-=(difference_type r) noexcept;
    private_ptr operator+(difference_type r) noexcept;
    private_ptr operator-(difference_type r) noexcept;
};

template <class T> class private_ptr<T[]> {
public:
    //types:
    typedef T element_type;
    typedef ptrdiff_t difference_type;
    typedef add_private_t<T>& reference;
    typedef const add_private_t<T>& const_reference;
    typedef add_private_t<T>* pointer;
    typedef const add_private_t<T>* const_pointer;

    //constructors:
    constexpr private_ptr() noexcept;
    explicit private_ptr(pointer p) noexcept;
    private_ptr(const private_ptr &r) noexcept;
    private_ptr(private_ptr &&r) noexcept;
    constexpr private_ptr(nullptr_t) noexcept;

    //assignment:
    private_ptr &operator=(const private_ptr &r) noexcept;
    private_ptr &operator=(private_ptr &&r) noexcept;
    private_ptr &operator=(pointer r) noexcept;
    private_ptr &operator=(nullptr_t) noexcept;

    //observers:
    reference operator[](size_t pos) const noexcept;
    pointer get() const noexcept;
    explicit operator bool() const noexcept;

    //modifiers:
    pointer release() noexcept;
    void reset(pointer p) noexcept;
    void reset(nullptr_t p = nullptr) noexcept;
    void swap(private_ptr& r) noexcept;

    private_ptr& operator++() noexcept;
    private_ptr operator++(int) noexcept;
    private_ptr& operator--() noexcept;
    private_ptr operator--(int) noexcept;
    private_ptr &operator+=(difference_type r) noexcept;
    private_ptr &operator-=(difference_type r) noexcept;
    private_ptr operator+(difference_type r) noexcept;
    private_ptr operator-(difference_type r) noexcept;
};

template<class T, class U>
bool operator==(const private_ptr<T>& a, const private_ptr<U>& b) noexcept;
template<class T, class U>
bool operator!=(const private_ptr<T> &a, const private_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<(const private_ptr<T> &a, const private_ptr<U> &b) noexcept;
template<class T, class U>
bool operator>(const private_ptr<T> &a, const private_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<=(const private_ptr<T> &a, const private_ptr<U> &b) noexcept;
template<class T, class U>
bool operator>=(const private_ptr<T> &a, const private_ptr<U> &b) noexcept;

template<class T>
bool operator==(const private_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator==(nullptr_t, const private_ptr<T> &x) noexcept;
template<class T>
bool operator!=(const private_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator!=(nullptr_t, const private_ptr<T> &x) noexcept;
template<class T>
bool operator<(const private_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator<(nullptr_t, const private_ptr<T> &x) noexcept;
template<class T>
bool operator>(const private_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator>(nullptr_t, const private_ptr<T> &x) noexcept;
template<class T>
bool operator<=(const private_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator<=(nullptr_t, const private_ptr<T> &x) noexcept;
template<class T>
bool operator>=(const private_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator>=(nullptr_t, const private_ptr<T> &x) noexcept;

template<class T>
void swap(private_ptr<T>& a, private_ptr<T>& b) noexcept;

}
```

## **constant_ptr 类**

```cpp
namespace cl
{
    template <class T> class constant_ptr
    {
    public:
        //types:
        typedef T element_type;
```
