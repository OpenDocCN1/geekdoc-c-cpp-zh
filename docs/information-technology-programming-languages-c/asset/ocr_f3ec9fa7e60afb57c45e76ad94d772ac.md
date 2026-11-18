```
bad_cast& operator=(const bad_cast&) noexcept;
 const char* what() const noexcept override;
 };
```

The class bad_cast defines the type of objects thrown as exceptions by the implementation to report the execution of an invalid dynamic_cast expression (8.2.7).

```
bad_cast() noexcept;
```

Effects: Constructs an object of class bad_cast.

```
bad_cast(const bad_cast&) noexcept;
bad_cast& operator=(const bad_cast&) noexcept;
```

Effects: Copies an object of class bad_cast.

Returns: An implementation-defined NTBS.

Remarks: The message may be a null-terminated multibyte string (20.4.2.1.5.2), suitable for conversion and display as a wstring (24.3, 25.4.1.4)

# 21.7.4 Class bad_typeid [bad.typeid]

```
namespace std {
 class bad_typeid : public exception {
 public:
  bad_typeid() noexcept;
  bad_typeid(const bad_typeid&) noexcept;
  bad_typeid& operator=(const bad_typeid&) noexcept;
  const char* what() const noexcept override;
 };
}
```

The class bad_typeid defines the type of objects thrown as exceptions by the implementation to report a null pointer in a typeid expression (8.2.8).

```
bad_typeid() noexcept;
```

Effects: Constructs an object of class bad_typeid.

```
bad_typeid(const bad_typeid&) noexcept;
bad_typeid& operator=(const bad_typeid&) noexcept;
```

Effects: Copies an object of class bad_typeid.

Returns: An implementation-defined NTBS.

Remarks: The message may be a null-terminated multibyte string (20.4.2.1.5.2), suitable for conversion and display as a wstring (24.3, 25.4.1.4)

# 21.8 Exception handling [support.exception]

The header <exception> defines several types and functions related to the handling of exceptions in a C++ program.