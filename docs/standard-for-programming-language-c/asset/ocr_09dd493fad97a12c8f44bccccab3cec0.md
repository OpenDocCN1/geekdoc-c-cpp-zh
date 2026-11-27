```cpp
constexpr error_category() noexcept;
```
1 Effects: Constructs an object of class error_category.
```cpp
bool operator==(const error_category& rhs) const noexcept;
```
2 Returns: this == &rhs.
```cpp
bool operator!=(const error_category& rhs) const noexcept;
```
3 Returns: !(*this == rhs).
```cpp
bool operator<(const error_category& rhs) const noexcept;
```
4 Returns: less<error_category<>>()(this, &rhs).
[Note: less (20.14.7) provides a total ordering for pointers. — end note]

# 19.5.2.4 Program defined classes derived from error_category [syserr.errcat.derived]

```cpp
virtual const char* name() const noexcept = 0;
```
1 Returns: A string naming the error category.

```cpp
virtual error_condition default_error_condition(int ev) const noexcept;
```
2 Returns: An object of type error_condition that corresponds to ev.

```cpp
virtual bool equivalent(int code, const error_condition& condition) const noexcept;
```
3 Returns: true if, for the category of error represented by *this, code is considered equivalent to condition; otherwise, false.

```cpp
virtual bool equivalent(const error_code& code, int condition) const noexcept;
```
4 Returns: true if, for the category of error represented by *this, code is considered equivalent to condition; otherwise, false.

# 19.5.2.5 Error category objects [syserr.errcat.objects]

```cpp
const error_category& generic_category() noexcept;
```
1 Returns: A reference to an object of a type derived from class error_category. All calls to this function shall return references to the same object.
2 Remarks: The object's default_error_condition and equivalent virtual functions shall behave as specified for the class error_category. The object's name virtual function shall return a pointer to the string "generic".

```cpp
const error_category& system_category() noexcept;
```
3 Returns: A reference to an object of a type derived from class error_category. All calls to this function shall return references to the same object.
4 Remarks: The object's equivalent virtual functions shall behave as specified for class error_category. The object's name virtual function shall return a pointer to the string "system". The object's default_error_condition virtual function shall behave as follows:
If the argument ev corresponds to a POSIX errno value posv, the function shall return error_category().default_error_condition(posv, generic_category()). Otherwise, the function shall return error_condition(ev, system_category()). What constitutes correspondence for any given operating system is unspecified.
[Note: The number of potential system error codes is large and unbounded, and some may not correspond to any POSIX errno value. Thus implementations are given latitude in determining correspondence. — end note]