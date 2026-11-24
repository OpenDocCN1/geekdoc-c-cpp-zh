
Because consteval is always evaluated at compile-time, we can pass any constexpr function or constant value to as_constant, forcing compile-time evaluation on it. The lovely result is that in ⑥ we can get rid of the constexpr for the variable, which enables us to later modify value2 because the variable is no longer implicitly const.

There is one caveat to as_constant. This helper requires not only the constructor to constexpr but also the destructor.

## 12.5.2 Force compile-time evaluation for compile-time checks

While the as_constant helper has its benefits, I wish to explore a bit more what you can do with consteval to improve your code. Let’s assume we want to build a string formatting function, format, as shown in Listing 12.18.

```
template<class... Args>
string format(std::string_view fmt, const Args&... args);
```

The function format is a typical variadic template, helping us to maintain the type-safety. One issue we have is how do we ensure that the format string matches the parameter? For standardized elements like printf, compilers do such a check at compile-time and warn once they find that a format specifier doesn’t match the type. The problematic part is, they can do this only for the functions and types they know. For our custom format function, they don’t because they cannot know whether std::string_view (Std-Box 3.1 on page 117) here really means format string. Plus, when we add custom format specifiers, they are also lost. We can teach compilers this using various compiler-specific attributes. Such an approach requires additional knowledge and makes the code compiler-dependent. The more critical part is we have to remember this step! Shouldn’t we tell the compiler about such a check so no one will notice?

The ability to write such a check in the language we use to write the rest of our code is beneficial, as is sharing code. Why bother writing a compile-time check if we still need a run-time check? Let’s approach this by altering the signature of format, or more precisely, the format string slightly as illustrated in Listing 12.19.

```
template<class... Args>
string format(format_string<Args...> fmt, const Args&... args);
```

Yes, that isn't much. All we did was change std::string_view to a type called format_string. The parameter pack Args of format is forwarded to format_string, but only the types, not the values. This may seem like a minor change, but this change is what enables the rest of the machinery. Now, format_string knows the format string and the types. Remember, we do not need to care for actual values at this point. The check is only about whether a format specifier matches the given type. What is behind format_string? Look for yourself in Listing 12.20.

```cpp
template<class... Args>
struct basic_format_string {
  std::string_view str;  // Holds the actual format string
};

template<class T>
requires std::is_convertible_v<const T&, std::string_view>
constexpr basic_format_string(
    const T& s)  // A constexpr constructor
  : str(s) {
  string out{};

  // Use the regular format function
  Formatter(out, str, Args{...});
};

// Make constructor working without arguments
template<class... Args>
using format_string =
    basic_format_string<std::type_identity_t<Args>...>;
```

What you can see is that format_string is a struct template that stores a std::string_view. This std::string_view was previously exposed in the signature from format. All basic_format_string has in addition is a constexpr constructor. But this is the key. Thanks to other relaxations, namely dynamic allocations in constexpr functions, we can use std::string together with the regular Formatter function. Sharing the code that does the actual formatting at run-time with the compile-time code that leverages the throw triggered in case of a formatting error, which yields a compile-time error.

This is an example of how various independent-looking features come together. The power of constexpr helps us to force the constructor into a compile-time execution. Then, the dynamic allocations during compile-time allow a `constexpr std::string`. Such a compile-time `std::string` will enable us to share the formatter code in compile-time. Absolutely no need for a dedicated check function.

One caveat I wish to point out lies in 6. The whole thing only works with default constructible types. A close look reveals that in 6 I'm using Args to create all necessary parameters via braced initialization.

## 12.5.3 is_constant_evaluated doesn't make it compile-time

Coming from the last section, we learned to use `std::is_constant_evaluated` only in a regular if. This brings another caveat. We cannot call a constexpr function in the `std::is_constant_evaluated` path. Consider the example in Listing 12.21.

```cpp
constexpr int CompileTime(int i)
{
    return i;
}

constexpr int Dual(int i)
{
    if(std::is_constant_evaluated()) {
        return CompileTime(i) + 1;
    } else {
        return 42;
    }
}
```

We have a constexpr function Dual. Inside of this function, a `std::is_constant_evaluated()` is used to determine the mode. The desire is to call CompileTime() during compile-time. This is a constexpr function and, therefore, must be executed at compile-time. At first glance, the code looks reasonable, but if you feed this to your compiler, it will reject the code. The thing is how the machinery works internally, specifically for run-time. The `std::is_constant_evaluated()` is used in a run-time if. It must be as we learned in §12.2.2 on page 308. The result for the run-time path is, that `std::is_constant_evaluated()` returns false, making the code look like this:

```
constexpr int Dual(int i)
{
    if(false) {
        return CompileTime(i) + 1;
    } else {
        return 42;
    }
}
```

Now, it is constantly false, but its body is there. The optimizer or the compiler will kick the body out at some point, as they understand that the code there is dead code for run-time. However, this happens after the body of the `if` is evaluated. But this evaluation triggers a call to `CompileTime`, our consteval function. A call to this function requires passing the parameter `i`, which is now a run-time value. This is a run-time value, which makes the evaluation of `CompileTime` outside of a compile-time context impossible, leading to a compiler error.

## 12.6 constinit: Initialize a non-const object at compile-time

The new keyword we talk about in this section, constinit, is slightly different from what we have with constexpr or consteval. While both constexpr and consteval directly lead to a change, constinit is an assertion that asserts that a variable is initialized with constant initialization.

The scope of constinit is therefore limited to variables with static storage duration, e.g., global variables or static variables. Table 12.2 on page 322 provides an overview of the different compile-time keywords and their application areas.

## Table 12.2: The application areas of constexpr, consteval, and constinit.

| Keyword | Function | Local variable | Global variable | Local static variable |
|---|---|---|---|---|
| constexpr | ✓ | ✓ | ✓ | ✓ |
| consteval | ✓ | | | |
| constinit | | | ✓ | ✓ |

## 12.6.1 The static initialization order problem

Asserting that a variable is initialized at compile-time is valuable in the case you are fighting with what is called the static initialization problem. Consider the code in Listing 12.23.

```
struct Air {
Air(int amount)
: _amount(amount)
{
}

void Consume(int v) { _amount -= v; }
int Available() const { return _amount; }

private:
int _amount;
};

struct Human {
Human(int breath);
};

Air air(9); 1 Create global air object
Human human(5); 2 Create global human object

Human::Human(int breath)
{
air.Consume(breath); 3 Depends on air
}
```

Here we have two data structures, Air and Human. Whenever a Human object is created, the object consumes air. Hence, there is a call to air.Consume in the constructor of Human. Certainly, this is something you should be careful of anyway when dealing with global variables. Still, sometimes, this is the code we (have to) write.

The first thing I wish to point your attention to is that Air is fully implemented in the declaration. It could as well be one of these header-only types. Now, for some reason, Human only declares its constructor, but the implementation is out-of-line. Imagine it being in a cpp-file.

The second thing is that in A and B two objects of each datatype are created. The air object initially contains enough air for a single human object.

The question now is, if we check, say in main, air.Available, what is the number returned? Okay, the math is easy, 9 - 5 = 4. Do we agree that 4 is... our expectation? Looking at the code as presented, this expectation is true.

Now, what if the code is changed slightly, as shown in Listing 12.24?

```
1 Human human(5);  // Create global human object
2 Air air(9);      // Create global air object
```

The difference here is, that the Human object is created before the Air object. Do you still think that the result of air.Available is 4? If not, what is the result?

The answer is 9. Because air has not been constructed while human was constructed. This is what is called the static initialization problem. The code may work for some time until some refactoring moves the two variables around. Maybe they are in two different translation units, and the new build systems chose a separate compilation order. Bam, our program starts behaving differently for no apparent reason.

Making the constructor of Air constexpr is a way to fix this situation. The code shown in Listing 12.25 does work, regardless of the declaration order of the two objects air and human.

```
1 struct Air {
2   constexpr Air(int amount)
3     : _amount(amount) {
4   }
5 }
```
