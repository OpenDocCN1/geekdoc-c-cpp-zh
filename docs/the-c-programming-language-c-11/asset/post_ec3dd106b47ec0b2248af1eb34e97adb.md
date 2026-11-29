
| | terminate (§iso.18.8.3, §iso.18.8.4) |
|---|---|
| h=get_terminate() | h is the current terminate handler; noexcept |
| h=set_terminate(h) | h becomes the current terminate handler; h2 is the previous terminate handler; noexcept |
| terminate() | Terminate the program; noreturn; noexcept |
| uncaught_exception() | Has an exception been thrown on the current thread and not yet been caught? noexcept |

Avoid using these functions, except very occasionally set_terminate() and terminate(). A call of terminate() terminates a program by calling a terminate handler set by a call of set_terminate(). The – almost always correct – default is to immediately terminate the program. For fundamental operating system reasons, it is implementation-defined whether destructors for local objects are invoked when terminate() is called. If terminate() is invoked as the result of a noexcept violation, the system is allowed (important) optimizations that imply that the stack may even be partially unwound (§iso.15.5.1).

It is sometimes claimed that uncaught_exception() can be useful for writing destructors that behave differently depending on whether a function is exited normally or by an exception. However, uncaught_exception() is also true during stack unwinding (§13.5.1) after the initial exception has been caught. I consider uncaught_exception() too subtle for practical use.

## 30.4.2 Assertions

The standard provides:

| | Assertions (§iso.7) |
|---|---|
| static_assert(e,s) | Evaluate e at compile time; give s as a compiler error message if !e |
| assert(e) | If the macro NDEBUG is not defined, evaluate e at run time and if !e, write a message to cerr and abort(); if NDEBUG is defined, do nothing |

For example:

```
template<typename T>
void draw_all(vector<T>& v)
{
    static_assert(is_base_of<Shape,T>(),"non-Shape type for draw_all()");
    for (auto p : v) {
        assert(p!=nullptr);
        // ...
    }
}
```

The assert() is a macro found in <cassert>. The error message produced by assert() is implementation-defined but should contain the source file name (__FILE__), and the source line number (__LINE__) containing the assert().

Asserts are (as they should be) used more frequently in production code than in small illustrative textbook examples.

The name of the function (__func__) may also be included in the message. It can be a serious mistake to assume that the assert() is evaluated when it is not. For example, given a usual compiler setup, assert(p=nullptr) will catch an error during debugging, but not in the final shipped product. For a way to manage assertions, see §13.4.

## 30.4.3 system_error

In <system_error>, the standard library provides a framework for reporting errors from the operating system and lower-level system components. For example, we may write a function to check a file name and then open a file like this:

```
ostream& open_file(const string& path)
{
    auto dn = split_into_directory_and_name(path); // split into {path,name}
    error_code err (does_directory_exist(dn.first)); // ask “the system” about the path
    if (err) { // err!=0 means error
        // ... see if anything can be done ...
        if (cannot_handle_err)
            throw system_error(err);
    }
    // ...
    return ostream(path);
}
```

Assuming that “the system” doesn't know about C++ exceptions, we have no choice about whether to deal with error codes or not; the only questions are “where?” and “how?” In <system_error>, the standard library provides facilities for classifying error codes, for mapping system-specific error codes into more portable ones, and for mapping error codes into exceptions:

| | System Error Types |
|---|---|
| error_code | Holds a value identifying an error and the category of that error; system-specific (§30.4.3.1) |
| error_category | A base class for types used to identify the source and encoding of a particular kind (category) of error code (§30.4.3.2) |
| system_error | A runtime_error exception containing an error_code (§30.4.3.3) |
| error_condition | Holds a value identifying an error and the category of that error; potentially portable (§30.4.3.4) |
| errc | enum class with enumerators for error codes from <cerrno> (§40.3); basically POSIX error codes |
| future_errc | enum class with enumerators for error codes from <future> (§42.4.4) |
| io_errc | enum class with enumerators for error codes from <ios> (§38.4.4) |

### 30.4.3.1 Error Codes

When an error “bubbles up” from a lower level as an error code, we must handle the error it represents or turn it into an exception. But first we must classify it: different systems use different error codes for the same problem, and different systems simply have different kinds of errors.

| error_code (§iso.19.5.2) |
| --- |
| `error_code ec {};` Default constructor: ec=(0,&generic_category); noexcept |
| `error_code ec (n,cat);` ec=(n,cat); cat is an error_category; and n is an int representing an error in cat; noexcept |
| `error_code ec (n);` ec=(n,&generic_category); n represents an error; n is a value of type EE for which is_error_code_enum<EE>::value==true; noexcept |
| `ec.assign(n,cat)` ec=(n,cat); cat is an error_category; n represents an error; n is a value of type EE for which is_error_code_enum<EE>::value==true; noexcept |
| `ec=n` ec=(n,&generic_category); ec=make_error_code(n); n represents an error; n is a value of type EE for which is_error_code_enum<EE>::value==true; noexcept |
| `ec.clear()` `n=ec.value()` `cat=ec.category()` `s=ec.message()` ec=(0,&generic_category()); noexcept n is ec’s stored value; noexcept cat is a reference to ec’s stored category; noexcept s is a string representing ec potentially used as an error message; ec.category().message(ec.value()) |
| `bool b (ec);` Convert ec to bool; b is true if ec represents an error; that is, b==false means “no error”; explicit |
| `ec==ec2` Either or both of ec and ec2 can be an error_code; to compare equal ec and ec2 must have equivalent category(s) and equivalent value(s); if ec and ec2 are of the same type, equivalence is defined by ==; if not, equivalence is defined by category().equivalent(). |
| `ec!=ec2` `ec<ec2` An order ec.category()<ec2.category() || (ec.category()==ec2.category() && ec.value()<ec2.value()) |
| `e==ec.default_error_condition()` e is a reference to an error_condition: ec.category().default_error_condition(ec.value()) |
| `os<<ec` Write ec.name() to the ostream os |
| `ec=make_error_code(e)` e is an error_code: ec=error_code(static_cast<int>(e),&generic_category()) |

For a type representing the simple idea of an error code, error_code provides a lot of members. It is basically as simple map from an integer to a pointer to an error_category:

```
class error_code {
public:
// representation: (value,category) of type (int,const error_category*)
};
```

An `error_category` is an interface to an object of a class derived from `error_category`. Therefore, an `error_category` is passed by reference and stored as a pointer. Each separate `error_category` is represented by a unique object.

Consider again the `open_file()` example:

```
ostream& open_file(const string& path)
{
    auto dn = split_into_directory_and_name(path); // split into (path,name)
    if (error_code err = (does_directory_exist(dn.first))) { // ask "the system" about the path
        if (err==erc::permission_denied) {
            // ...
        }
        else if (err==erc::not_a_directory) {
            // ...
        }
        throw system_error(err); // I can't do anything locally
    }
    // ...
    return ostream(path);
}
```

The `errc` codes are described in §30.4.3.6. Note that I used an if-then-else chain rather than the more obvious `switch`-statement. The reason is that `==` is defined in terms of equivalence, taking both the `error_category()` and the `error_value()` into account.

The operations on `error_code`s are system-specific. In some cases, `error_code`s can be mapped into `error_condition`s (§30.4.3.4) using the mechanisms described in §30.4.3.5. An `error_condition` is extracted from an `error_code` using `default_error_condition()`. An `error_condition` typically contains less information than an `error_code`, so it is usually a good idea to keep the `error_code` available and only extract its `error_condition` when needed.

Manipulating `error_code`s does not change the value of `errno` (§13.12, §40.3). The standard library leaves the `error_code`s provided by other libraries unchanged.

### 30.4.3.2 Error Categories

An `error_category` represents a classification of errors. Specific errors are represented by a class derived from class `error_category`:

```
class error_category {
public:
// ... Interface to specific categories derived from error_category ...
};
```
