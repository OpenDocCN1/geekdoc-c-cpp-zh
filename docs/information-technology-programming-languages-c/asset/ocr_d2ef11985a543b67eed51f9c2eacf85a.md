cate that such types are eligible for class error_code and class error_condition automatic conversions, respectively.

# 22.5.2 Class error_category

# 22.5.2.1 Class error_category overview

1 The class error_category serves as a base class for types used to identify the source and encoding of a particular category of error code. Classes may be derived from error_category to support categories of errors in addition to those defined in this document. Such classes shall behave as specified in this subclause. [Note: error_category objects are passed by reference, and two such objects are equal if they have the same address. This means that applications using custom error_category types should create a single object of each such type. -- end note]

```
namespace std {
class error_category {
public:
constexpr error_category() noexcept;
virtual ~error_category();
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
}
```

# 22.5.2.2 Class error_category virtual members

+   virtual ~error_category();
+   1) Effects: Destroys an object of class error_category.

+   virtual const char* name() const noexcept = 0;
+   2) Returns: A string naming the error category.

+   virtual error_condition default_error_condition(int ev) const noexcept;
+   3) Returns: error_condition(ev, *this).

+   virtual bool equivalent(int code, const error_condition& condition) const noexcept;
+   4) Returns: default_error_condition(code) == condition.

+   virtual bool equivalent(const error_code& code, int condition) const noexcept;
+   5) Returns: *this == code.category() && code.value() == condition.

+   virtual string message(int ev) const = 0;
+   6) Returns: A string that describes the error condition denoted by ev.