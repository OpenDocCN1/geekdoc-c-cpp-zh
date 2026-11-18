
## 22.5.4 Class error_condition

### 22.5.4.1 Class error_condition overview

The class error_condition describes an object used to hold values identifying error conditions. [Note: error_condition values are portable abstractions, while error_code values (22.5.3) are implementation specific. — end note]

```
namespace std {
class error_condition {
public:
// 22.5.4.2, constructors
error_condition() noexcept;
error_condition(int val, const error_category& cat) noexcept;
template <class ErrorConditionEnum>
error_condition(ErrorConditionEnum e) noexcept;

// 22.5.4.3, modifiers
void assign(int val, const error_category& cat) noexcept;
template <class ErrorConditionEnum>
error_condition& operator=(ErrorConditionEnum e) noexcept;
void clear() noexcept;

// 22.5.4.4, observers
int value() const noexcept;
const error_category& category() const noexcept;
string message() const;
explicit operator bool() const noexcept;

private:
int val_; // exposition only
const error_category* cat_; // exposition only
};
}
```

### 22.5.4.2 Class error_condition constructors

```
error_condition() noexcept;
```

- 1. Effects: Constructs an object of type error_condition.
- 2. Postconditions: val_ == 0 and cat_ == &generic_category().

```
error_condition(int val, const error_category& cat) noexcept;
```

- 3. Effects: Constructs an object of type error_condition.
- 4. Postconditions: val_ == val and cat_ == &cat.

```
template <class ErrorConditionEnum>
error_condition(ErrorConditionEnum e) noexcept;
```

- 5. Effects: Constructs an object of type error_condition.
- 6. Postconditions: *this == make_error_condition(e).
- 7. Remarks: This constructor shall not participate in overload resolution unless is_error_condition_enum_v<ErrorConditionEnum> is true.

### 22.5.4.3 Class error_condition modifiers

```
void assign(int val, const error_category& cat) noexcept;
```

- 1 Postconditions: val_ == val and cat_ == &cat.

```
template <class ErrorConditionEnum> error_condition& operator=(ErrorConditionEnum e) noexcept;
```

- 2 Postconditions: *this == make_error_condition(e).
- 3 Returns: *this.
- 4 Remarks: This operator shall not participate in overload resolution unless is_error_condition_enum_v<ErrorConditionEnum> is true.

```
void clear() noexcept;
```

- 5 Postconditions: value() == 0 and category() == generic_category().

### 22.5.4.4 Class error_condition observers

```
int value() const noexcept;
```

- 1 Returns: val_.

```
const error_category& category() const noexcept;
```

- 2 Returns: *cat_.

```
string message() const;
```

- 3 Returns: category().message(value()).

```
explicit operator bool() const noexcept;
```

- 4 Returns: value() != 0.

### 22.5.4.5 Class error_condition non-member functions

```
error_condition make_error_condition(errc e) noexcept;
```

- 1 Returns: error_condition(static_cast<int>(e), generic_category()).

## 22.5.5 Comparison functions

```
bool operator<(const error_code& lhs, const error_code& rhs) noexcept;
```

- 1 Returns: lhs.category() < rhs.category() || (lhs.category() == rhs.category() && lhs.value() < rhs.value())

```
bool operator<(const error_condition& lhs, const error_condition& rhs) noexcept;
```

- 2 Returns: lhs.category() < rhs.category() || (lhs.category() == rhs.category() && lhs.value() < rhs.value())

```
bool operator==(const error_code& lhs, const error_code& rhs) noexcept;
```

- 3 Returns: lhs.category() == rhs.category() && lhs.value() == rhs.value()

```
bool operator==(const error_code& lhs, const error_condition& rhs) noexcept;
```

- 4 Returns:
    lhs.category().equivalent(lhs.value(), rhs) || rhs.category().equivalent(lhs, rhs.value())

```
bool operator==(const error_condition& lhs, const error_code& rhs) noexcept;
```

- 5 Returns:
    rhs.category().equivalent(rhs.value(), lhs) || lhs.category().equivalent(rhs, lhs.value())

```
bool operator==(const error_condition& lhs, const error_condition& rhs) noexcept;
```

- 6 Returns:
    lhs.category() == rhs.category() && lhs.value() == rhs.value()

```
bool operator!=(const error_code& lhs, const error_code& rhs) noexcept;
bool operator!=(const error_code& lhs, const error_condition& rhs) noexcept;
bool operator!=(const error_condition& lhs, const error_code& rhs) noexcept;
bool operator!=(const error_condition& lhs, const error_condition& rhs) noexcept;
```

- 7 Returns: !(lhs == rhs).

## 22.5.6 System error hash support [syserr.hash]

```
template <> struct hash<error_code>;
template <> struct hash<error_condition>;
```

The specializations are enabled (23.14.15).

## 22.5.7 Class system_error [syserr.syserr]

### 22.5.7.1 Class system_error overview [syserr.syserr.overview]

The class system_error describes an exception object used to report error conditions that have an associated error code. Such error conditions typically originate from the operating system or other low-level application program interfaces.

> [ Note: If an error represents an out-of-memory condition, implementations are encouraged to throw an exception object of type bad_alloc (21.6.3.1) rather than system_error. — end note ]

```
namespace std {
class system_error : public runtime_error {
public:
system_error(error_code ec, const string& what_arg);
system_error(error_code ec, const char* what_arg);
system_error(error_code ec);
system_error(int ev, const error_category& ecat, const string& what_arg);
system_error(int ev, const error_category& ecat, const char* what_arg);
system_error(error_code ec, const error_category& ecat, const string& what_arg);
system_error(error_code ec, const error_category& ecat, const char* what_arg);
const char* what() const noexcept override;
};
}
```

### 22.5.7.2 Class system_error members [syserr.syserr.members]

```
system_error(error_code ec, const string& what_arg);
```

- 1 Effects: Constructs an object of class system_error.
- 2 Postconditions: code() == ec and string(what()).find(what_arg) != string::npos.

```
system_error(error_code ec, const char* what_arg);
```

Effects: Constructs an object of class `system_error`.

Postconditions: `code() == ec` and `string(what()).find(what_arg) != string::npos`.

```
system_error(error_code ec);
```

Effects: Constructs an object of class `system_error`.

Postconditions: `code() == ec`.

```
system_error(int ev, const error_category& ecat, const string& what_arg);
```

Effects: Constructs an object of class `system_error`.

Postconditions: `code() == error_code(ev, ecat)` and `string(what()).find(what_arg) != string::npos`.

```
system_error(int ev, const error_category& ecat, const char* what_arg);
```

Effects: Constructs an object of class `system_error`.

Postconditions: `code() == error_code(ev, ecat)` and `string(what()).find(what_arg) != string::npos`.

```
system_error(int ev, const error_category& ecat);
```

Effects: Constructs an object of class `system_error`.

Postconditions: `code() == error_code(ev, ecat)`.

```
const error_code& code() const noexcept;
```

Returns: `ec` or `error_code(ev, ecat)`, from the constructor, as appropriate.

```
const char* what() const noexcept override;
```

Returns: An NTBS incorporating the arguments supplied in the constructor.

[Note: The returned NTBS might be the contents of `what_arg` + `": "` + `code.message()`. — end note]

## 23 General utilities library [utilities]

This Clause describes utilities that are generally useful in C++ programs; some of these utilities are used by other elements of the C++ standard library. These utilities are summarized in Table 34.

| Subclause | Header(s) |
| :--- | :--- |
| 23.2 Utility components | <utility> |
| 23.3 Compile-time integer sequences | <utility> |
| 23.4 Pairs | <utility> |
| 23.5 Tuples | <tuple> |
| 23.6 Optional objects | <optional> |
| 23.7 Variants | <variant> |
| 23.8 Storage for any type | <any> |
| 23.9 Fixed-size sequences of bits | <bitset> |
| 23.10 Memory | <memory> <cstdint> |
| 23.11 Smart pointers | <memory> |
| 23.12 Memory resources | <memory_resource> |
| 23.13 Scoped allocators | <scoped_allocator> |
| 23.14 Function objects | <functional> |
| 23.15 Type traits | <type_traits> |
| 23.16 Compile-time rational arithmetic | <ratio> |
| 23.17 Time utilities | <chrono> <ctime> |
| 23.18 Type indexes | <typeindex> |
| 23.19 Execution policies | <execution> |

### 23.1 General [utilities.general]

This subclause contains some basic function and class templates that are used throughout the rest of the library.

### 23.2 Utility components [utility]

### 23.2.1 Header <utility> synopsis [utility.syn]

```
#include <initializer_list> // see 21.9.1

namespace std {
// 23.2.2, operators
namespace rel_ops {
template<class T> bool operator!=(const T&, const T&);
template<class T> bool operator> (const T&, const T&);
template<class T> bool operator<=(const T&, const T&);
template<class T> bool operator>=(const T&, const T&);
}
}
```
