1 The class exception defines the base class for the types of objects thrown as exceptions by C++ standard library components, and certain expressions, to report errors detected during program execution.

2 Each standard library class T that derives from class exception shall have a publicly accessible copy constructor and a publicly accessible copy assignment operator that do not exit with an exception. These member functions shall meet the following postcondition: If two objects lhs and rhs both have dynamic type T and lhs is a copy of rhs, then strcmp(lhs.what(), rhs.what()) shall equal 0.

```
exception() noexcept;
```

```
exception(const exception& rhs) noexcept;
exception& operator=(const exception& rhs) noexcept;
```

4 Effects: Copies an exception object.

5 Postconditions: If this and rhs both have dynamic type exception then the value of the expression strcmp(what(), rhs.what()) shall equal 0.

```
virtual ~exception();
```

6 Effects: Destroys an object of class exception.

```
virtual const char* what() const noexcept;
```

7 Returns: An implementation-defined NTBS.

8 Remarks: The message may be a null-terminated multibyte string (17.4.2.1.5.2), suitable for conversion and display as a wstring (21.3, 22.4.1.4). The return value remains valid until the exception object from which it is obtained is destroyed or a non-const member function of the exception object is called.

# 18.8.3 Class bad_exception [bad.exception]

```
namespace std {
class bad_exception : public exception {
public:
bad_exception() noexcept;
bad_exception(const bad_exception&) noexcept;
bad_exception& operator=(const bad_exception&) noexcept;
const char* what() const noexcept override;
};
}
```

1 The class bad_exception defines the type of the object referenced by the exception_ptr returned from a call to current_exception (18.8.6) when the currently active exception object fails to copy.

```
bad_exception() noexcept;
```

2 Effects: Constructs an object of class bad_exception.

```
bad_exception(const bad_exception&) noexcept;
bad_exception& operator=(const bad_exception&) noexcept;
```

3 Effects: Copies an object of class bad_exception.

```
const char* what() const noexcept override;
```

4 Returns: An implementation-defined NTBS.

5 Remarks: The message may be a null-terminated multibyte string (17.4.2.1.5.2), suitable for conversion and display as a wstring (21.3, 22.4.1.4).