```
```cpp
text_file_busy,
        timed_out,
        too_many_files_open_in_system,
        too_many_files_open,
        too_many_links,
        too_many_symbolic_link_levels,
        value_too_large,
        wrong_protocol_type,
        };
```
```

```
```cpp
template <> struct is_error_condition_enum<errc> : true_type {};
```
```

# // 19.5.3.5, non-member functions

```
```cpp
error_code make_error_code(errc e) noexcept;
```
```

```
```cpp
template <class charT, class traits>
basic_ostream<charT, traits>&
operator<<(basic_ostream<charT, traits>& os, const error_code& ec);
```
```

# // 19.5.4.5, non-member functions

```
```cpp
error_condition make_error_condition(errc e) noexcept;
```
```

# // 19.5.5, comparison functions

```
```cpp
bool operator==(const error_code& lhs, const error_code& rhs) noexcept;
bool operator<(const error_code& lhs, const error_code& rhs) noexcept;
bool operator!=(const error_code& lhs, const error_code& rhs) noexcept;
bool operator>(const error_code& lhs, const error_code& rhs) noexcept;
bool operator<=(const error_code& lhs, const error_code& rhs) noexcept;
bool operator>=(const error_code& lhs, const error_code& rhs) noexcept;
bool operator==(const error_condition& lhs, const error_condition& rhs) noexcept;
bool operator!=(const error_condition& lhs, const error_condition& rhs) noexcept;
bool operator<(const error_condition& lhs, const error_condition& rhs) noexcept;
bool operator>(const error_condition& lhs, const error_condition& rhs) noexcept;
bool operator<=(const error_condition& lhs, const error_condition& rhs) noexcept;
bool operator>=(const error_condition& lhs, const error_condition& rhs) noexcept;
```
```

# // 19.5.6, hash support

```
```cpp
template <class T> struct hash;
template <> struct hash<error_code>;
template <> struct hash<error_condition>;
```
```

# // 19.5, system error support

```
```cpp
template <class T> constexpr bool is_error_code_enum_v
        = is_error_code_enum<T>::value;
template <class T> constexpr bool is_error_condition_enum_v
        = is_error_condition_enum<T>::value;
}
```
```

1 The value of each enum errc constant shall be the same as the value of the <cerrno> macro shown in the above synopsis. Whether or not the <system_error> implementation exposes the <cerrno> macros is unspecified.

2 The is_error_code_enum and is_error_condition_enum may be specialized for user-defined types to indicate that such types are eligible for class error_code and class error_condition automatic conversions,