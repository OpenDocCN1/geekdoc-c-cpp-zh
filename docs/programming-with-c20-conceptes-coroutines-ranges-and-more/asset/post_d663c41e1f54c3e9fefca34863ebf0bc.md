
## 4.3 Applying modules to an existing code base

After we have covered the basics of modules, time has come to see how they work in code and how you can apply them to an existing codebase.

### 4.3.1 Down with namespace details

As a first example, I want to consider the Normalize function we previously saw in Listing 4.1 on page 132. The code originally comes from C++ Insights. Here is the code again, for convenience.

```cpp
namespace details {
    inline std::string ConvertToBoolString(bool b)
    {
        return b ? std::string("true") : std::string("false");
    }
} // namespace details

template<class T>
inline decltype(auto) Normalize(const T& arg)
{
    // Handle bool's first, we like their string representation.
    if constexpr(std::is_same_v<std::remove_cref_t<T>, bool>) {
        return details::ConvertToBoolString(arg);
    } else if constexpr(std::is_integral_v<T>) {
        return std::to_string(arg);
    } else {
        return (arg);
    }
}
```

There are more conversion functions available, and in Normalize, you can see that the function does different things when the type T is bool or something else. Let's focus on the bool case for today.

To convert a bool into a std::string, I have a function called ConvertToBoolString. If you look at the function definition of ConvertToBoolString, or better, where this definition is located, you can spot that I put ConvertToBoolString into a namespace called details. Other people have different names. Sometimes I call that namespace helper. I once saw hands_off. They all aim to carry the same intent, saying, this is part of internal implementation, please don't use the symbols in here somewhere. Yes, sometimes I have something to hide.

However, this approach is very weak. First of all, nobody knows what details means. Within the entire project? Only within this header file? Do you want to tell me this is a detail of the implementation that only I know, but can I use the symbols in this namespace everywhere I want?

There are more interpretations for us humans. For the compiler, this namespace simply means that we need to write details:: to reach ConvertToBoolString. That's all. The code will get processed each time this header file is included, and will also be compiled if required. And of course, everyone who is able to type details:: before the function name is allowed to use ConvertToBoolString, as far as the compiler is concerned.

Looking at the code again, we can say that we failed badly without any better options. We cannot get the compiler to check and obey the meaning of whatever name we have chosen for that namespace.

But that is the past. Let's see how modules improve everything.

### 4.3.2 Now I can hide my secrets from you...

With C++20's modules, we can shape our API design in a much better, robust way. Have a look at the C++20 version below.

```cpp
export module strcat;  // Declare and export a module strcat

import <type_traits>;
import <string>;

// The namespace is gone
std::string ConvertToBoolString(bool b)
{
    return b ? std::string{"true"} : std::string{"false"};
}
```

![](img/803936c2944ddb5f3b4ce388d7d44814_138_0.png)

```cpp
export template<class T>
inline decltype(auto) Normalize(const T& arg)
{
  // Handle bools first, we like their string representation.
  if constexpr(std::is_same_v<std::decay_t<T>, bool>) {
    return ConvertToBoolString(arg);  // Again, namespace is gone
  } else if constexpr(std::is_integral_v<T>) {
    return std::to_string(arg);
  } else {
    return (arg);
  }
}
```

First, I start declaring that this file is a named module strcat in 1. Next, as in a header file, I import the required headers, <type_traits> and <string>, for this module. Here I use header unit for best performance.

Then in 2, we see ConvertToBoolString again. The implementation is unchanged, except that the function is no longer in a dedicated namespace. Why? Simply because the namespace is no longer necessary. As I stated before, the name of this namespace wasn't helpful. The intention was to mark the elements in this namespace private. With modules and without saying export for a symbol, we get this meaning, which the compiler automatically understands and obeys for free. Not having to come up with a name for a namespace here leaves us this energy for the really important names. In terms of clean code, I think this approach is also better. We manage to reduce this code to its essence.

Moving on to 3, we see Normalize, which like ConvertToBoolString, is unchanged, except that the function declaration starts with export. By that, we tell the compiler, and our fellow developers, that Normalize is a function that this module exports for use in importing modules or files. Everything that is not marked export is unusable outside our module.

### 4.3.3 What you gain

With the new ability to mark functions as private (or not exported), we have a better way to guarantee a stable Application Binary Interface (ABI) for our customers if we are a library vendor. Why? Because we can now explicitly name the symbols which should be exported and can hide the others. That way, we no longer expose internals that we may want to change later. For example, suppose one day I’m able to make `ConvertToBoolString` constexpr. That’s not something my library customers should see. On the other hand, I might decide to remove `inline`. In the old world, that would risk an ABI break, because the compiler has the right to inline this function but isn’t required to. Adding or removing `inline` can lead to an ABI break. That is still the case for exported functions, but no longer for private ones.

The ability to express the difference between private and public symbols is what I think is by far the most valuable part of modules. For the first time, we have a mechanism to state which symbols we want to be exported – leaving us with the choice to have module-private symbols to shape our code internally, without any caveats, as others are no longer allowed to call internal parts. In some sense, modules give us a control similar to what we have always had with classes for ages.

What we just saw applies to other patterns unrelated to modules. For example, the Pointer to implementation (PIMPL) idiom is often used to speed up compile-times. With modules, we can write normal code without the indirection that PIMPL requires.

### 4.3.4 Templates in modules

It was always there but let me point out that with Normalize we looked at a function template the entire time. This answers the question of whether we can have templates in modules. Yes, we can. Because a module is compiled into something like an Abstract Syntax Tree (AST), the definition is preserved allowing us to instantiate a template from the compiled module.

### 4.3.5 Down with DEBUG

Remember that I told you that only header unit preserve macros, but named modules don’t? That is a good thing! Yes, there are still places where they are needed. But let’s inspect a case where we can use modules to move a define further away.

Consider the following case. We have some code that should only be executed while the binary is compiled in debug mode.

```cpp
#ifdef DEBUG
std::cout << "Debugging is enabled\n";
#endif
```

Admittedly this is a no-brainer. But lots of defines around the codebase make an analysis of our code harder as well as working with that code. Suppose someone accidentally deletes the semicolon. How fast you would detect this error depends on whether you always compile the debug mode or only when needed. In the latter case, weeks can go by until you notice that there is an error, and then tracking down the source of the error becomes much harder. While removing the semicolon is rare, a change in a function's API is the more common source of running into trouble here.

A much better way, which has nothing to do with modules, yet, is switching to a constexpr if (see Std-Box 1.3 on page 41):

```cpp
if constexpr(DEBUG) { std::cout << "Debugging is enabled\n"; }
```

That way, the faulty code is compiled, even in release mode, but discarded there. The code snippet can be improved a bit further, moving the define further away:

```cpp
if constexpr(IsDebugEnabled()) {
std::cout << "Debugging is enabled\n";
}
```

We hide the define behind a constexpr, or, if you wish to peek to Chapter 12 on page 301, even a constexpr function:

```cpp
constexpr bool IsDebugEnabled()
{
return DEBUG;
}
```

We ensure that IsDebugEnabled returns a bool, making our code type-safe at this point. While this is already an excellent approach, it has nothing to do with modules, correct? Well, the thing that has bothered me for a long time is that DEBUG
