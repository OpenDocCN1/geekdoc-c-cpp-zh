```
~~~cpp
undef = undef_channel };

template<class T, size_t Size>
struct vec
{
    using element_type = T;
    using vector_type = make_vector_t<T, Size>;
    static constexpr size_t size = Size;

    vec( ) = default;
    vec(const vec &) = default;
    vec(vec &&) = default;

    vec(const vector_type &r) noexcept;
    vec(vector_type &&r) noexcept;

    template <class... Params>
    vec(Params... params) noexcept;

    vec& operator=(const vec &) = default;
    vec& operator=(vec &&) = default;

    vec& operator=(const vector_type &r) noexcept;
    vec& operator=(vector_type &&r) noexcept;

    operator vector_type() const noexcept;

    vec& operator++() noexcept;
    vec& operator++(int) noexcept;
    vec& operator--() noexcept;
    vec& operator--(int) noexcept;
    vec& operator+=(const vec &r) noexcept;
    vec& operator+=(const element_type &r) noexcept;
    vec& operator-=(const vec &r) noexcept;
    vec& operator-=(const element_type &r) noexcept;
    vec& operator*=(const vec &r) noexcept;
    vec& operator*=(const element_type &r) noexcept;
    vec& operator/=(const vec &r) noexcept;
    vec& operator/=(const element_type &r) noexcept;
    vec& operator%=(const vec &r) noexcept;
    vec& operator%=(const element_type &r) noexcept;

    template <size_t... Sizes>
    auto swizzle() noexcept;

    template <size_t... Sizes>
    auto swizzle() const noexcept;

#ifndef SIMPLE_SWIZZLES
    auto x() noexcept;
...
}
~~~
```