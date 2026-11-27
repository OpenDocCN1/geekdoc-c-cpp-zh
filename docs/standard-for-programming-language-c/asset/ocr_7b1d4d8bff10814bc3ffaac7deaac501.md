```
constexpr T operator()(const T& x) const;

1 Returns: -x.

template <> struct bit_not<void> {
  template <class T> constexpr auto operator()(T&& t) const
    -> decltype(-std::forward<T>(t));
  using is_transparent = unspecified;
};

template <class T> constexpr auto operator()(T&&) const
  -> decltype(-std::forward<T>(t));

2 Returns: -std::forward<T>(t).
```

# 20.14.10 Function template not_fn

```
template<class F> unspecified not_fn(F&& f);

1 Effects: Equivalent to return call_wrapper(std::forward<F>(f)); where call_wrapper is an
exposition only class defined as follows:
  class call_wrapper {
    using FD = decay_t<F>;
    FD fd;
    explicit call_wrapper(F&& f);
  public:
    call_wrapper(call_wrapper&&) = default;
    call_wrapper(const call_wrapper&) = default;
    template<class... Args>
    auto operator()(Args&&...) &
      -> decltype(declval<result_of_t<FD&(Args&&...)>>());
    template<class... Args>
    auto operator()(Args&&...) const&
      -> decltype(declval<result_of_t<const FD&(Args&&...)>>());
    template<class... Args>
    auto operator()(Args&&...) &&
      -> decltype(declval<result_of_t<FD(Args&&...)>>());
    template<class... Args>
    auto operator()(Args&&...) const&&
      -> decltype(declval<result_of_t<const FD(Args&&...)>>());
  };

explicit call_wrapper(F&& f);

2 Requires: FD shall satisfy the requirements of MoveConstructible. is_constructible_v<FD, F> shall
be true. fd shall be a callable object (20.14.2).
3 Effects: Initializes fd from std::forward<F>(f).
4 Throws: Any exception thrown by construction of fd.

template<class... Args>
```