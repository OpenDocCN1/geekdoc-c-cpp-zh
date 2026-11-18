
Returns: less<const error_category*>()(this, &rhs).

[ Note: less (20.8.5) provides a total ordering for pointers. — end note ]

## 19.5.1.4 Program defined classes derived from error_category [syserr.errcat.derived]

```
virtual const char *name() const noexcept = 0;
```

- 1 Returns: A string naming the error category.

```
virtual error_condition default_error_condition(int ev) const noexcept;
```

- 2 Returns: An object of type error_condition that corresponds to ev.

```
virtual bool equivalent(int code, const error_condition& condition) const noexcept;
```

- 3 Returns: true if, for the category of error represented by *this, code is considered equivalent to condition; otherwise, false.

```
virtual bool equivalent(const error_code& code, int condition) const noexcept;
```

- 4 Returns: true if, for the category of error represented by *this, code is considered equivalent to condition; otherwise, false.

## 19.5.1.5 Error category objects [syserr.errcat.objects]

```
const error_category& generic_category() noexcept;
```

- 1 Returns: A reference to an object of a type derived from class error_category. All calls to this function shall return references to the same object.

- 2 Remarks: The object's default_error_condition and equivalent virtual functions shall behave as specified for the class error_category. The object's name virtual function shall return a pointer to the string "generic".

```
const error_category& system_category() noexcept;
```

- 3 Returns: A reference to an object of a type derived from class error_category. All calls to this function shall return references to the same object.

- 4 Remarks: The object's equivalent virtual functions shall behave as specified for class error_category. The object's name virtual function shall return a pointer to the string "system". The object's default_error_condition virtual function shall behave as follows:

If the argument ev corresponds to a POSIX errno value posv, the function shall return error_condition(posv, generic_category()). Otherwise, the function shall return error_condition(ev, system_category()). What constitutes correspondence for any given operating system is unspecified.

[ Note: The number of potential system error codes is large and unbounded, and some may not correspond to any POSIX errno value. Thus implementations are given latitude in determining correspondence. — end note ]

## 19.5.2 Class error_code [syserr.errcode]

### 19.5.2.1 Class error_code overview [syserr.errcode.overview]

- 1 The class error_code describes an object used to hold error code values, such as those originating from the operating system or other low-level application program interfaces. [ Note: Class error_code is an adjunct to error reporting by exception. — end note]

```
namespace std {
class error_code {
public:
// 19.5.5.2 constructors:
error_code() noexcept;
error_code(int val, const error_category& cat) noexcept;
template <class ErrorCodeEnum>
error_code(ErrorCodeEnum e) noexcept;
error_code(const ErrorCodeEnum e) noexcept;
// 19.5.5.3 modifiers:
void assign(int val, const error_category& cat) noexcept;
template <class ErrorCodeEnum>
error_code& operator=(ErrorCodeEnum e) noexcept;
void clear() noexcept;
// 19.5.5.4 observers:
int value() const noexcept;
const error_category& category() const noexcept;
error_condition default_error_condition() const noexcept;
string message() const noexcept;
explicit operator bool() const noexcept;
private:
int val_; // exposition only
const error_category* cat_; // exposition only
};
// 19.5.5.5 non-member functions:
error_code make_error_code(errc e) noexcept;
bool operator<(const error_code& lhs, const error_code& rhs) noexcept;
template <class charT, class traits>
basic_ostream<charT, traits>&
operator<<(basic_ostream<charT, traits>& os, const error_code& ec);
} // namespace std
```

### 19.5.2.2 Class error_code constructors [syserr.errcode.constructors]

error_code() noexcept;

- 1. Effects: Constructs an object of type error_code.
- 2. Postconditions: val_ == 0 and cat_ == &system_category().

error_code(int val, const error_category& cat) noexcept;

- 3. Effects: Constructs an object of type error_code.
- 4. Postconditions: val_ == val and cat_ == &cat.

template <class ErrorCodeEnum>
error_code(ErrorCodeEnum e) noexcept;

- 5. Effects: Constructs an object of type error_code.
- 6. Postconditions: *this == make_error_code(e).
- 7. Remarks: This constructor shall not participate in overload resolution unless is_error_code_enum<ErrorCodeEnum>::value is true.

### 19.5.2.3 Class error_code modifiers [syserr.errcode.modifiers]

```
void assign(int val, const error_category& cat) noexcept;
```

- 1 Postconditions: val_ == val and cat_ == &cat.

```
template <class ErrorCodeEnum> error_code& operator=(ErrorCodeEnum e) noexcept;
```

- 2 Postconditions: *this == make_error_code(e).
- 3 Returns: *this.
- 4 Remarks: This operator shall not participate in overload resolution unless is_error_code_enum<ErrorCodeEnum>::value is true.

```
void clear() noexcept;
```

- 5 Postconditions: value() == 0 and category() == system_category().

### 19.5.2.4 Class error_code observers [syserr.errcode.observers]

```
int value() const noexcept;
```

- 1 Returns: val_.

```
const error_category& category() const noexcept;
```

- 2 Returns: *cat_.

```
error_condition default_error_condition() const noexcept;
```

- 3 Returns: category().default_error_condition(value()).

```
string message() const;
```

- 4 Returns: category().message(value()).

```
explicit operator bool() const noexcept;
```

- 5 Returns: value() != 0.

### 19.5.2.5 Class error_code non-member functions [syserr.errcode.nonmembers]

```
error_code make_error_code(errc e) noexcept;
```

- 1 Returns: error_code(static_cast<int>(e), generic_category()).

```
bool operator<(const error_code& lhs, const error_code& rhs) noexcept;
```

- 2 Returns: lhs.category() < rhs.category() || lhs.category() == rhs.category() && lhs.value() < rhs.value().

```
template <class charT, class traits> basic_ostream<charT, traits>& operator<<(basic_ostream<charT, traits>& os, const error_code& ec);
```

- 3 Effects: os << ec.category().name() << ':' << ec.value().

## 19.5.3 Class error_condition [syserr.errccondition]

### 19.5.3.1 Class error_condition overview [syserr.errccondition.overview]

- 1 The class error_condition describes an object used to hold values identifying error conditions. [ Note: error_condition values are portable abstractions, while error_code values (19.5.2) are implementation specific. — end note]

```
namespace std {
class error_condition {
public:
// 19.5.3.2 constructors:
error_condition() noexcept;
error_condition(int val, const error_category& cat) noexcept;
template <class ErrorConditionEnum>
error_condition(ErrorConditionEnum e) noexcept;

// 19.5.3.3 modifiers:
void assign(int val, const error_category& cat) noexcept;
template <class ErrorConditionEnum>
error_condition& operator=(ErrorConditionEnum e) noexcept;
void clear() noexcept;

// 19.5.3.4 observers:
int value() const noexcept;
const error_category& category() const noexcept;
string message() const;
explicit operator bool() const noexcept;

private:
int val_; // exposition only
const error_category* cat_; // exposition only
};
} // namespace std

// 19.5.3.5 non-member functions:
bool operator==(const error_condition& lhs, const error_condition& rhs) noexcept;
```

### 19.5.3.2 Class error_condition constructors [syserr.errccondition.constructors]

error_condition() noexcept;

- 1 Effects: Constructs an object of type error_condition.
- 2 Postconditions: val_ == 0 and cat_ == &generic_category().

error_condition(int val, const error_category& cat) noexcept;

- 3 Effects: Constructs an object of type error_condition.
- 4 Postconditions: val_ == val and cat_ == &cat.

template <class ErrorConditionEnum>
error_condition(ErrorConditionEnum e) noexcept;
