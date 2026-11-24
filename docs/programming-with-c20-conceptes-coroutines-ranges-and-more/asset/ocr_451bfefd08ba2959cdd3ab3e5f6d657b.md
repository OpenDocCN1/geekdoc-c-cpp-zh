errno. Since C++11 errno is thread-safe, that reduces the number of issues in a multi-threaded program.

But how do we transport the result and the errno value at the time up our call-stack if we do not like to sprinkle the POSIX API all over our code-base? Say we like to create an abstraction function Open which calls on POSIX platforms open. One approach for the return-type of Open is to provide an aggregate, consisting of an entry for errno and one holding the actual return value. Let's call this aggregate ReturnCode.

```
struct ReturnCode {
    int ReturnCode;
    int err;
};

auto Open(std::string_view fileName)
{
    return ReturnCode(open(fileName.data()), errno);
}
```

That looks good. Now that we have an abstraction for the POSIX open let's create another one for read. The interface of read is much like the one of close, except that it takes a file descriptor instead of a filename and a buffer to read the data to. Oh, and there is one more slight difference, the return-type of open is ssize_t, not int. The one can be larger than the other. To be type-safe here, we need another aggregate for read. If we look further, for example, lseek we find another return-type off_t. Of course, we can create a new aggregate for each of these functions, but a more generic approach would be a good thing. Let us make the return value in ReturnCode a type template parameter and with that ReturnCode a template. The change is easy:

```
template<typename T>
struct ReturnCode {
    T returncode;   Make the return code's type generic
    int err;
};
```