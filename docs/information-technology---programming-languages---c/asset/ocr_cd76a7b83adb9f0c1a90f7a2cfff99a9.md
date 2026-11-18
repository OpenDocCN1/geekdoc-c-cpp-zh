if they have the same address. This means that applications using custom error_category types should create a single object of each such type. — end note]

```
namespace std {
class error_category {
public:
    virtual "error_category() noexcept;
    error_category(const error_category&) = delete;
    error_category& operator=(const error_category&) = delete;
    virtual const char* name() const noexcept = 0;
    virtual error_condition default_error_condition(int ev) const noexcept;
    virtual bool equivalent(int code, const error_condition& condition) const noexcept;
    virtual bool equivalent(const error_code& code, int condition) const noexcept;
    virtual string message(int ev) const = 0;

    bool operator==(const error_category& rhs) const noexcept;
    bool operator!=(const error_category& rhs) const noexcept;
    bool operator<(const error_category& rhs) const noexcept;
};

const error_category& generic_category() noexcept;
const error_category& system_category() noexcept;

} // namespace std
```

# 19.5.1.2 Class error_category virtual members [syserr.errcat.virtuals]

```
virtual const char* name() const noexcept = 0;
```

+   1 Returns: A string naming the error category.

```
virtual error_condition default_error_condition(int ev) const noexcept;
```

+   2 Returns: error_condition(ev, *this).

```
virtual bool equivalent(int code, const error_condition& condition) const noexcept;
```

+   3 Returns: default_error_condition(code) == condition.

```
virtual bool equivalent(const error_code& code, int condition) const noexcept;
```

+   4 Returns: *this == code.category() && code.value() == condition.

```
virtual string message(int ev) const = 0;
```

+   5 Returns: A string that describes the error condition denoted by ev.

# 19.5.1.3 Class error_category non-virtual members [syserr.errcat.nonvirtuals]

```
bool operator==(const error_category& rhs) const noexcept;
```

+   1 Returns: *this == rhs.

```
bool operator!=(const error_category& rhs) const noexcept;
```

+   2 Returns: !(*this == rhs).

```
bool operator<(const error_category& rhs) const noexcept;
```

§ 19.5.1.3