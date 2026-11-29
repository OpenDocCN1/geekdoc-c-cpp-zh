Asserts are (as they should be) used more frequently in production code
than in small illustrative textbook examples.

# **874 Standard-Library Overview**

# **Chapter 30**

The name of the function (`__func__`) may also be included in the message.
It can be a serious mistake to assume that the `assert() is evaluated when it`
is not. For example, given a usual compiler setup, `assert(p!=nullptr)` will
catch an error during debugging, but not in the final shipped product.

For a way to manage assertions, see §13.4.

# **30.4.3 system_error**

In `<system_error>`, the standard library provides a framework for
reporting errors from the operating system and lower-level system
components. For example, we may write a function to check a file name
and then open a file like this:

```
```
ostringstream& open_file(const string& path)
{
    auto dn = split_into_directory_and_name(path);

    // split into {path,name}

    error_code err {does_directory_exist(dn.first)}; // ask "the system" about
    the path if (err) {
        // err!=0 means error

        // ... see if anything can be done ...
    }

    if (cannot_handle_err)
        throw system_error(err);
```
```