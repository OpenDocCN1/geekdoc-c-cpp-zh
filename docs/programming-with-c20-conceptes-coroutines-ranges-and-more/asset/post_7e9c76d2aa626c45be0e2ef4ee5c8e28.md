
only non-volatile non-static data members and base classes, which are literal types.

We can fulfill these requirements with, for example, a class that contains a char array and has a constexpr constructor that initializes this array. Like this:

```cpp
struct fixed_string {
char data[5];

constexpr fixed_string(const char* str)
{
    std::copy_n(str, 5, data);
}
};
```

The type, fixed_string, is a literal class type. Yet, we can say that fixed_string is a fairly unusable type. As presented, the size of the array is fixed. The way the constructor takes the argument does not allow us to check whether the provided string is less than our 5 char array. While this is an example of a literal class, the result is quite unusable and unsafe.

## 9.3.1 A first contact with class types as NTTP

To make fixed_string usable, we need to make the type a template itself. We can still supply a class template, which is a literal class as an NTTP. That is still within the set of rules. How about this version:

```cpp
template<typename CharT, std::size_t N>
struct fixed_string {
CharT data[N];

constexpr fixed_string(const CharT (&str)[N])
{
    std::copy_n(str, N, data);
}
};
```

That looks much better. Our fixed_string now, thanks to the compiler, deduces the type and the size of the array we pass in the constructor. A potential initialization of fixed_string can be this:

```cpp
fixed_string fs{"Hello, C++20"};
```

Thanks to CTAD, we learned about that in §8.4 on page 241, we do not need more code. The compiler figures out how to instantiate a fixed_string object.

Now we have our base-line. Let's see the new part and pass fixed_string as NTTP to a template. We use a class template called FixedStringContainer, which takes a fixed_string and contains a method print. Guess what? This method prints out the contents of the string. Here it is:

```cpp
template<fixed_string Str> ➊ Here we have a NTTP
struct FixedStringContainer {
    void print() {
        std::cout << Str.data << '\n'; ➋ Use Str
    }
};

void Use() {
    ➌ We can instantiate the template with a string
    FixedStringContainer<"Hello, C++"> fc{};
    fc.print(); ➍ For those who believe it only if they see it
}
```

In ➊, we see an NTTP. And for the first time, this NTTP is a class. We can use Str, the NTTP, inside FixedStringContainer like any other NTTP. Str feels like a variable that is present inside FixedStringContainer.

We can create an object of type FixedStringContainer straight forward, as shown in ➋. Seeing a string between the angle brackets is probably unfamiliar. Finally then in ➌, the print function is invoked, printing the string. Now this shows an interesting mixture of compile-time and run-time. While the NTTP Str is supplied at compile-time, the template we access the contents later at run-time with print.

Before we move to a real-world example for good use of `fixed_string`, I first like to talk briefly about compile-time data.

## 9.3.2 What compile-time data do we have

I often get the question of why things should be made `constexpr`. The questions come from people who know and have understood the basics of `constexpr`. They know that the compiler can evaluate a constructor at compile-time in certain places, and with that setup an entire entity at compile-time. The question is not about these details, people ask where to apply `constexpr`. Some say, if everything is `constexpr` and the compiler evaluates that at compile-time, we never need to run that program. We already have the answer. Totally true. We never have this situation. That is why people are looking for scenarios where `constexpr` makes sense.

When looking for places where we can meaningfully apply `constexpr`, we often end up with type-safe replacements for macros. Calculations of constants are another example. Sometimes this leads to an entire object being created at compile-time. One thing that people often seem to overlook is, in my experience, all that data that is present in our code, and sometimes this data is directly there. No calculations. We have already seen multiple such cases. All the format strings in Chapter 5 on page 145 are an example of data that is available at compile-time. Let’s use that data in a value-adding way.

## 9.4 Building a format function with specifier count check

For a long time, something I wanted was a type-safe format or print function that checks at compile-time that the number of specifiers provided to match the number of arguments. I like to build such a function with you.

Why at compile-time? Because compile-time is the best place! At run-time, we need to ensure that our test cases cover every use of a print function. As great as `std::format` is, the current design checks at run-time, acknowledging errors with an exception. I like to avoid exceptions as long as possible and instead find these kinds of errors as early as possible.

With `fixed_string`, we already have a good foundation for a static specifier checking `print` function.

What do we need to build such a function? Something like we've previously seen with FixedStringContainer and a function that counts the identifiers. To make this implementation fit into a book, we use some simplifications. We assume printf-like identifiers starting with a percent sign. We further define that there are no escapes for the format string. With these requirements, we can build the following class template FormatString:

```cpp
template<fixed_string Str> // A Takes the fixed string as NTTP
struct FormatString {
    // B Store the string for easy access
    static constexpr auto fmt = Str;

    // C Use ranges to count all the percent signs.
    static constexpr auto numArgs =
        std::ranges::count(fmt.data(), '%');

    // D For usability provide a conversion operator
    operator const auto *() const { return fmt.data(); }
};
```

What do we have in these few lines of code? First, we see again fixed_string as NTTP, in A. The class template FormatString then stores an instance of fixed_string in the form of a static constexpr variable as static member, as shown in B. With the reduced specification for format specifiers, all we have to do to get the number of specifiers provided in a string is to count the percent signs. What better to use than an algorithm from the STL. Does using ranges also sound good to you? Well, then we use them. As we can see in C, numArgs is used to count the number of percent signs in a string.

We see something that is not important for now, but there for the sake of usability, the conversion operator, as shown in D. This is a good base. Now, how does the print function look?

## 9.4.1 A first print function

Our print function must be a variadic function template, that is for sure. print takes the format string as first argument, as usual. Just that in our case, this is not of type const char* but FormatString. That format string is followed by the optional arguments. To make our life easier, we use the abbreviated function syntax from Concepts, we have seen those in §1.9 on page 34, and declare the first parameter with auto. Otherwise, we would have to write code that deduces FormatString. Then inside print in the first version, we simply call printf. This is how print looks:

```cpp
void print(auto fmt, const auto&... args)
{
    printf(fmt, args...);
}
```

In Listing 9.8, we can now see the use of the conversion operator of FormatString to const char*. Without the conversion operator, we would have to pass fmt.s. Using print looks the following:

```cpp
print(FormatString<"%s, %s">(), "Hello", "C++20");
```

Aside from the fact that so far, we have only written a bunch of code, which does not yet improve anything, we now have also more to type when passing the format string to print. This is annoying. Improvements are fine, but they are not that great if they come with too many complications. Having to spell out the creating of a FormatString object all the time is such a complication. So before we move on with anything else, let's first figure out whether we can improve this. Otherwise, our solution would probably not be accepted by users.

## 9.4.2 Optimizing the format string creation

Well, one obvious solution would be to shorten the name FormatString to a one or two-letter type name. Certainly doable, with a high chance of clashing with another type, created with the same shortening need. No, we don't do that. The name carries information. We just don't like to see and type this information at the call side.

There is a much better solution available since C++11, and thanks to improvements in C++20, this solution is usable here. I talk about user-defined literals (UDLs). _fs seems like an appropriate short UDL.
