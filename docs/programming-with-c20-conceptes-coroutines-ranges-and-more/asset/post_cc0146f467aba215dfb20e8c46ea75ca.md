
all our types with this name, but I like to overstate it here a little. More important than the name of the type is the deleted default constructor in 3. Below are two attempts to create an object of type NotDefaultConstructible on the stack without initializing x explicitly. Look at it and answer the question, what do you think C++ does?

```
// NotDefaultConstructible ndc1;  This statement does not compile
                                    as intended

    What do you think does this statement does?
NotDefaultConstructible ndc2{};
```

So hands up, who thinks that ndc2 does rightfully not compile? We did all we could to make it fail at compile-time, so what can possibly go wrong? Well, according to C++17 rules for aggregates, the braced initialization finds a way to default initialize ndc2. But wait, you say, there is always the C++98 trick making the special member private. The code below now does for sure not compile, right?

```
struct NotDefaultConstructible {
    int x;

private:
    // Prevent default construction
    NotDefaultConstructible() = delete;
};

// NotDefaultConstructible ndc1;  This statement does not compile
                                    as intended

    What do you think does this statement does?
NotDefaultConstructible ndc2{};
```

Well, do you really think that it doesn't compile, or is that more a wish? It is the latter. Even with a deleted private constructor, it does initialize ndc2. Why, you ask? Because braced initialization for aggregates can bypass the deleted constructor in C++17. I spare you the entire rules. Just take my word. This is the case. That the name of the types does not matter to the compiler is granted, but that our attempt to delete the default constructor does work for parenthesis but not for braced initialization is just unfortunate. This C++17 behavior caused a lot of surprised faces or laughter in my previous training classes.

The behavior is especially unfortunate as there were forces saying that everybody should use braced initialization, which is also called uniform initialization, which should always work. Well, from some point of view, we can say it did in C++17. C++20 took the liberty to fix this bizarre case, which is not backward compatible. Should you, by accident, have such code in your code-base, it will stop working in C++20, and you will get a compile error.

The C++20 behavior making both initialization forms produce the same result is more consistent. In addition, C++20 reduces the gap between parenthesis and braced initialization. The way it is done is that the type NotDefaultConstructible is no aggregate in C++20.

## 8.4 Class Template Argument Deduction for aggregates

![](img/803936c2944ddb5f3b4ce388d7d44814_241_0.png)

Imagine a situation where you are working with POSIX functions from C++ code. Say we like to use open to open a file. The open-call may fail for various reasons, including the file does not exist, or the process does not have permission to open it. All these conditions are signaled by the return value, which is -1 if the open-call fails, or a valid file descriptor otherwise. If the call to open fails, there are situations where we like to know the exact reason. If so, we need to inspect the global variable errno. Since C++11 errno is thread-safe, that reduces the number of issues in a multi-threaded program.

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

auto Open(std::string_view fileName)
{
    // We need to specify the type of the template parameter
    return ReturnCode<int>{open(fileName.data()), errno};
}
```

While the change itself is easy, you can see an additional change in Listing 8.28 on page 242. We need now to specify the type of that template parameter. If we do not do that, we get the following error from the compiler:

```
<source>:18:10: error: no viable constructor or deduction guide for deduction of template arguments of 'ReturnCode'
return ReturnCode(open(fileName), errno);
        ^
<source>:10:8: note: candidate function template not viable:
requires 1 argument, but 2 were provided
struct ReturnCode {
        ^
<source>:10:8: note: candidate function template not viable:
requires 0 arguments, but 2 were provided
1 error generated.
ASM generation compiler returned: 1
```

Specifying the type explicitly is for sure one approach, but if we think in generic code where that type may change with the platform's open equivalent, having to name the type in the wrapper is not what I want. We are looking for a simple solution, so no decltypeing. This is a situation for CTAD. We can write our own so-called deduction guide which tells the compiler how to deduce a type. In the error message, we see that the compiler already talked about a deduction guide. This helps the compiler to do exactly the same as it does when it comes to function templates. There the compiler can deduce function templates parameters on its own. For easy cases and classes, the compiler can generate a so-called implicit deduction guide. This makes it easier for us as users. Most things work out of the box. However, in this case, we have an aggregate, and CTAD in C++17 works only for classes automatically: Here is a C++17 version with a user-provided deduction guide:

```
template<typename T>
struct ReturnCode {
    T returncode;
    int err;
};

// Deduction guide
template<typename T>
ReturnCode(T, int) -> ReturnCode<T>;

auto Open(std::string_view fileName)
{
    // Works without specifying a type
    return ReturnCode(open(fileName.data()), errno);
}
```

As you can see in ④, we can now omit the type. This makes this whole construct much more generic.

## 8.3 C++17: Class Template Argument deduction guides

A deduction guide tells the compiler how to instantiate a class template. It is a hint for the class template argument deduction the compiler needs to perform, much like it did pre-C++17 for function template arguments already. The syntax is

```
TypeName(Parameters) -> TypeName<Parameters>
```

I omitted the template-head to make it more readable. You can read it like a function declaration with a trailing return type. Or you can see the first part as the constructor of a class, which tells with the arrow how to instantiate that class, given that the constructor is called with the set of parameters in that order.

However, the fact that we need to write this explicit deduction guide is a difference from classes. Let's try out an exercise. Say instead of using an aggregate, we use a class with private members, and we provide a constructor. For the sake of completeness, we then also provide the now necessary access functions:

```
template<typename T>
struct ReturnCode {
  ReturnCode(T t, int e)
    : returnCode(t)
    , err(e)
  {}

  auto GetReturnCode() const { return returnCode; }
  int GetErrno() const { return err; }

private:
  T returnCode;
  int err;
};

auto Open(std::string_view fileName)
{
  // Works without specifying a type
  return ReturnCode(open(fileName.data()), errno);
}
```

The compiler's reward for all our effort is that it now generates an implicit deduction guide for the version of ReturnCode modeled as a class. You cannot say all that effort was without a reward! But you can say that it is insane that we have to change the entire design just to get support from the compiler now for free. Well,
