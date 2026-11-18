```
template <class ErrorCodeEnum>
error_code(ErrorCodeEnum e) noexcept;
5   Effects: Constructs an object of type error_code.
6   Postconditions: *this == make_error_code(e).
7   Remarks: This constructor shall not participate in overload resolution unless
    is_error_code_enum_v<ErrorCodeEnum> is true.
```

# 22.5.3.3 Class error_code modifiers [syserr.errcode.modifiers]

```
void assign(int val, const error_category& cat) noexcept;
1   Postconditions: val == val and cat_ == &cat.
```

```
template <class ErrorCodeEnum>
error_code& operator=(ErrorCodeEnum e) noexcept;
2   Postconditions: *this == make_error_code(e).
3   Returns: *this.
4   Remarks: This operator shall not participate in overload resolution unless
    is_error_code_enum_v<ErrorCodeEnum> is true.
```

```
void clear() noexcept;
5   Postconditions: value() == 0 and category() == system_category().
```

# 22.5.3.4 Class error_code observers [syserr.errcode.observers]

```
int value() const noexcept;
1   Returns: val_.
```

```
const error_category& category() const noexcept;
2   Returns: *cat_.
```

```
error_condition default_error_condition() const noexcept;
3   Returns: category().default_error_condition(value()).
```

```
string message() const;
4   Returns: category().message(value()).
```

```
explicit operator bool() const noexcept;
5   Returns: value() != 0.
```

# 22.5.3.5 Class error_code non-member functions [syserr.errcode.nonmembers]

```
error_code make_error_code(errc e) noexcept;
1   Returns: error_code(static_cast<int>(e), generic_category()).
```

```
template <class charT, class traits>
basic_ostream<charT, traits>&
operator<<(basic_ostream<charT, traits>& os, const error_code& ec);
2   Effects: As if by: os << ec.category().name() << ':' << ec.value();
```