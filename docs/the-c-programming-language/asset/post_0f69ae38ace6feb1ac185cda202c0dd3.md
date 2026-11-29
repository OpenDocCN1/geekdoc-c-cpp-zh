
The name of the function (`__func__`) may also be included in the message. It can be a serious mistake to assume that the `assert()` is evaluated when it is not. For example, given a usual compiler setup, `assert(p!=nullptr)` will catch an error during debugging, but not in the final shipped product.

For a way to manage assertions, see §13.4.

## 30.4.3 system_error

In `<system_error>`, the standard library provides a framework for reporting errors from the operating system and lower-level system components. For example, we may write a function to check a file name and then open a file like this:

```cpp
ostream& open_file(const string& path)
{
    auto dn = split_into_directory_and_name(path);    // split into {path,name}

    error_code err {does_directory_exist(dn.first)};  // ask "the system" about the path
    if (err) {  // err!=0 means error

        // ... see if anything can be done ...

        if (cannot_handle_err)
            throw system_error(err);
    }

    // ...
    return ofstream(path);
}
```

Assuming that “the system” doesn’t know about C++ exceptions, we have no choice about whether to deal with error codes or not; the only questions are “where?” and “how?” In `<system_error>`, the standard library provides facilities for classifying error codes, for mapping system-specific error codes into more portable ones, and for mapping error codes into exceptions:

| System Error Types | |
| --- | --- |
| `error_code` | Holds a value identifying an error and the category of that error; system-specific (§30.4.3.1) |
| `error_category` | A base class for types used to identify the source and encoding of a particular kind (category) of error code (§30.4.3.2) |
| `system_error` | A `runtime_error` exception containing an `error_code` (§30.4.3.3) |
| `error_condition` | Holds a value identifying an error and the category of that error; potentially portable (§30.4.3.4) |
| `errc` | `enum class` with enumerators for error codes from `<cerrno>` (§40.3); basically POSIX error codes |
| `future_errc` | `enum class` with enumerators for error codes from `<future>` (§42.4.4) |
| `io_errc` | `enum class` with enumerators for error codes from `<ios>` (§38.4.4) |

### 30.4.3.1 Error Codes

When an error “bubbles up” from a lower level as an error code, we must handle the error represents or turn it into an exception. But first we must classify it: different systems use different error codes for the same problem, and different systems simply have different kinds of errors.

| error_code (§iso.19.5.2) |
| --- |
| `error_code ec {};` Default constructor: ec{0,&generic_category}; noexcept |
| `error_code ec(n,cat);` ec={n,cat}; cat is an error_category and n is an int representing an error in cat; noexcept |
| `error_code ec (n);` ec={n,&generic_category}; n represents an error; n is a value of type EE for which is_error_code_enum<EE>::value==true; noexcept |
| `ec.assign(n,cat)` ec={n,cat}; cat is an error_category; n represents an error; n is a value of type EE for which is_error_code_enum<EE>::value==true; noexcept |
| `ec=n` ec={n,&generic_category}; ec=make_error_code(n); n represents an error; n is a value of type EE for which is_error_code_enum<EE>::value==true; noexcept |
| `ec.clear()` ec={0,&generic_category()}; noexcept |
| `n=ec.value()` n is ec's stored value; noexcept |
| `cat=ec.category()` cat is a reference to ec's stored category; noexcept |
| `s=ec.message()` s is a string representing ec potentially used as an error message; ec.category().message(ec.value()) |
| `bool b (ec);` Convert to ec to bool; b is true if ec represents an error; that is, b==false means “no error”; explicit |
| `ec==ec2` Either or both of ec and ec2 can be an error_code; to compare equal ec and ec2 must have equivalent category(s) and equivalent value(s); if ec and ec2 are of the same type, equivalence is defined by ==; if not, equivalence is defined by category().equivalent(). |
| `ec!=ec2` `!(ec==ec2)` |
| `ec<ec2` An order: `((ec.category()==ec2.category()) && ec.value()<ec2.value())` |
| `e==ec.default_error_condition()` e is a reference to an error_condition: ec.category().default_error_condition(ec.value()) |
| `os<<ec` Write `ec.message()` to the ostream `os` |
| `ec=make_error_code(e)` e is an error: ec=error_code(static_cast<int>(e),&generic_category()) |

For a type representing the simple idea of an error code, error_code provides a lot of members. It is basically a simple map from an integer to a pointer to an error_category:

```cpp
class error_code {
public:
    // representation: {value,category} of type {int,const error_category*}
};
```

An error_category is an interface to an object of a class derived from error_category. Therefore, an error_category is passed by reference and stored as a pointer. Each separate error_category is represented by a unique object.

Consider again the open_file() example:

```cpp
ostream& open_file(const string& path)
{
    auto dn = split_into_directory_and_name(path);    // split into {path,name}

    if (error_code err {does_directory_exist(dn.first)}) {    // ask "the system" about the path
        if (err==errc::permission_denied) {
            // ...
        }
        else if (err==errc::not_a_directory) {
            // ...
        }
        throw system_error(err); // can't do anything locally
    }

    // ...
    return ofstream(path);
}
```

The errc error codes are described in §30.4.3.6. Note that I used an if-then-else chain rather than the more obvious switch-statement. The reason is that == is defined in terms of equivalence, taking both the error category() and the error value() into account.

The operations on error_codes are system-specific. In some cases, error codes can be mapped into error conditions (§30.4.3.4) using the mechanisms described in §30.4.3.5. An error_condition is extracted from an error_code using default_error_condition(). An error_condition typically contains less information than an error_code, so it is usually a good idea to keep the error_code available and only extract its error_condition when needed.

Manipulating error_codes does not change the value of errno (§13.1.2, §40.3). The standard library leaves the error states provided by other libraries unchanged.

### 30.4.3.2 Error Categories

An error_category represents a classification of errors. Specific errors are represented by a class derived from class error_category:

```cpp
class error_category {
public:
    // ... interface to specific categories derived from error_category ...
};
```

| | |
| --- | --- |
| | **error_category (§19.5.1.1)** |
| **cat.error_category()** | Destructor; virtual; noexcept |
| **s=cat.name()** | **s** is the name of **cat**; **s** is a C-style string; virtual; noexcept |
| **ec=cat.default_error_condition(n)** **cat.equivalent(n,ec)** | **ec** is the **error_condition** for **n** in **cat**; virtual; noexcept Is **ec.category()==cat** and **ec.value()==n**? |
| **cat.equivalent(ec,n)** | **ec** is an **error_condition**; virtual; noexcept Is **ec.category()==cat** and **ec.value()==n**? |
| **s=cat.message(n)** **cat==cat2** **cat1==cat2** **cat1<cat2** | **ec** is an **error_code**; virtual; noexcept **s** is a **string** describing the error **n** in **cat**; virtual Is **cat** the same category as **cat2**? noexcept !(**cat**==**cat2**); noexcept Is **cat<cat2** in an order based on **error_category** addresses: **std::less<const error_category*>(cat, cat2)**? noexcept |

Because *error_category* is designed to be used as a base class, no copy or move operations are provided. Access an *error_category* through pointers or references.

There are four named standard-library categories:

| | |
| --- | --- |
| | **Standard-library Error Categories (§19.5.1.1)** |
| **ec=generic_category()** **ec=system_category()** | **ec.name()=="generic"**; **ec** is a reference to an *error_category* **ec.name()=="system"**; **ec** is a reference to an *error_category*; represents system errors; if **ec** corresponds to a POSIX error then **ec.value()** equals that error's *errno* |
| **ec=future_category()** | **ec.name()=="future"**; **ec** is a reference to an *error_category*; represents errors from *<future>* |
| **iostream_category()** | **ec.name()=="iostream"**; **ec** is a reference to an *error_category*; represents errors from the *iostream* library |

These categories are necessary because a simple integer error code can have different meanings in different contexts (*categories*). For example, **1** means "operation not permitted" (*EPERM*) in POSIX, **1** is a generic code (*state*) for all errors as an *iostream* error, and **1** means "future already retrieved" (*future_already_retrieved*) as a *future* error.

### 30.4.3.3 Exception system_error

A *system_error* is used to report errors that ultimately originate in the parts of the standard library that deal with the operating system. It passes along an *error_code* and optionally an error-message string:

```cpp
class system_error : public runtime_error {
public:
  // ... 
};
```
