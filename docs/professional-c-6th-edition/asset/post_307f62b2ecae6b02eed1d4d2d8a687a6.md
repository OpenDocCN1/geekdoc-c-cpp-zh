
## Exercise 18-2: Take your implementation of the `Person` class from Exercise 15-4. Add a new module called `phone_book`, defining a `PhoneBook` class that stores one or more phone numbers as strings for a person. Provide member functions to add and remove person's phone numbers to/from a phonebook. Also provide a member function that returns a `vector` with all phone numbers for a given person. Test your implementation in your `main()` function. In all your tests, use the user-defined person literal developed in Exercise 15-4.

## Exercise 18-3: In Exercise 15-1 you developed your own `AssociativeArray`. Modify the test code in `main()` from that exercise to use one of the Standard Library containers instead.

## Exercise 18-4: Write an `average()` function (not a function template) to calculate the average of a sequence of `double` values. Make sure it works with a sequence or subsequence from a `vector` or an array. Test your code with both a `vector` and an array in your `main()` function.

## Bonus exercise: Can you convert your `average()` function into a function template? The function template should only be instantiatable with integral or floating-point types. What effect does it have on your test code in `main()`?

## Function Pointers, Function Objects, and Lambda Expressions

### WHAT'S IN THIS CHAPTER?

- How to use function pointers
- How to use pointers to class member functions
- What function objects are
- Which standard function objects are available and how to write your own
- How to use polymorphic function wrappers
- What lambda expressions are

### WILEY.COM DOWNLOADS FOR THIS CHAPTER

Please note that all the code examples for this chapter are available as part of this chapter's code download on the book's website at www.wiley.com/go/proc++16e on the Download Code tab.

Functions in C++ are first-class functions, as functions can be used in the same way as normal variables, such as passing them as arguments to other functions, returning them from other functions, and assigning them to variables. A term that often comes up in this context is a callback, representing something that can be called. It can be a function pointer or something that behaves like a function pointer, such as an object with an overloaded operator(), or an inline lambda expression. A class that overloads operator() is called a function object, or functor for short. Conveniently, the Standard Library provides a set of classes that can be used to create callback objects and to adapt existing callback objects. Lambda expressions allow you to create small inline callbacks right at the place where you need them, which improves the readability and maintainability of your code. It's time to take a closer look at the concept of callbacks, because many of the algorithms explained in the next chapter accept such callbacks to customize their behavior.

### FUNCTION POINTERS

You don't normally think about the location of functions in memory, but each function actually lives at a particular address. In C++, you can use functions as data; that is, C++ has first-class functions. In other words, you can take the address of a function and use it like you use a variable.

Function pointers are typed according to the parameter types and return type of compatible functions. Here's an example of a definition for a variable called fun capable of pointing to functions returning a Boolean and accepting two int arguments:

```
bool (*fun)(int, int);
```

Don't forget the parentheses around *fun; otherwise, this statement would not be a variable but a function prototype for a function named fun, accepting two ints and returning a pointer to a bool. The fun function pointer is uninitialized. As you know, uninitialized data should be avoided. You could initialize fun to nullptr as follows:

```
bool (*fun)(int, int) = nullptr;
```

### findMatches() Using Function Pointers

Another way to work with function pointers is to use type aliases. A type alias allows you to assign a type name to the family of functions that have the given characteristics. For example, the following defines a type called Matcher representing a pointer to any function that has two int parameters and returns a bool:

```
using Matcher = bool (*)(int, int);
```

The following type alias defines a type called MatchHandler for functions accepting a size_t and two ints and returning nothing:

```
using MatchHandler = void(*)(size_t, int, int);
```

Now that these types are defined, you can write a function that takes two callbacks as parameters: a Matcher and a MatchHandler. Functions that accept other functions as parameters, or functions that return a function are called higher-order functions. For example, the following function accepts two spans of integers, as well as a Matcher and MatchHandler. It iterates through the spans in parallel and calls the Matcher on corresponding elements of both spans. If the Matcher returns true, the MatchHandler is called with as first argument the position of the match, and as second and third arguments the values that caused the Matcher to return true. Notice that even though the Matcher and MatchHandler are passed in as variables, they can be called just like regular functions:

```
void findMatches(span<const int> values1, span<const int> values2,
Matcher matcher, MatchHandler handler)
{
if (values1.size() != values2.size()) { return; } // Must be same size.
for (size_t i { 0 }; i < values1.size(); ++i) {
    if (matcher(values1[i], values2[i])) {
        handler(i, values1[i], values2[i]);
    }
}
}
```

Note that this implementation requires that both spans have the same number of elements. To call the `findMatches()` function, all you need is any function that adheres to the defined `Matcher` type—that is, any function that takes in two ints and returns a `bool`—and a function that adheres to the `MatchHandler` type. Here is an example of a possible `matcher`, returning true if the two parameters are equal:

```
bool intEqual(int value1, int value2) { return value1 == value2; }
```

The following is an example of a `MatchHandler` that simply prints out the match:

```
void printMatch(size_t position, int value1, int value2)
{
    println("Match found at position {} ({}, {})", position, value1, value2);
}
```

The `intEqual()` and `printMatch()` functions can be passed as arguments to `findMatches()`, as follows:

```
vector values1 { 2, 5, 6, 9, 10, 1, 1 };
vector values2 { 4, 4, 2, 9, 0, 3, 1 };
println("Calling findMatches() using intEqual()");
findMatches(values1, values2, &intEqual, &printMatch);
```

The callback functions are passed to `findMatches()` by taking their addresses. Technically, the `&` is optional—if you omit it and only pass the function name, the compiler will know that you mean to take its address. The output is as follows:

```
Calling findMatches() using intEqual():
Match found at position 3 (9, 9)
Match found at position 6 (1, 1)
```

The benefit of function pointers lies in the fact that `findMatches()` is a generic function that compares parallel values in two vectors. As it is used in the previous example, it compares values based on equality. However, because it takes a function pointer, it could compare values based on other criteria. For example, the following function also adheres to the definition of `Matcher`:

```
bool bothOdd(int value1, int value2) { return value1 % 2 == 1 && value2 % 2 == 1; }
```

The following code snippet shows that `bothOdd()` can also be used in a call to `findMatches()`:

```
println("Calling findMatches() using bothOdd()");
findMatches(values1, values2, bothOdd, printMatch);
```

The output is as follows:

```
Calling findMatches() using bothOdd():
Match found at position 3 (9, 9)
Match found at position 5 (1, 3)
Match found at position 6 (1, 1)
```

By using function pointers, a single function, `findMatches()`, can be customized to different uses based on functions/callbacks passed in as arguments.

### findMatches() As a Function Template

You don't need to use explicit function pointer parameters for `findMatches()` to accept callback parameters. Instead, you can convert `findMatches()` to a function template. The only changes needed are to remove the `Matcher` and `MatchHandler` type aliases and to make `findMatches()` a function template. The changes are highlighted:

```cpp
template <typename Matcher, typename MatchHandler>
void findMatches(span<const int> values1, span<const int> values2,
                 Matcher matcher, MatchHandler handler)
{ /* ... */ }
```

Better yet is the following constrained function template. The `Matcher` template type parameter is constrained (see Chapter 12, "Writing Generic Code with Templates") with `predicate<int, int>` to make sure the user supplies a callable that can be called with two `int` arguments and returns a Boolean. Similarly, the `MatchHandler` template type parameter is constrained to callbacks that can be called with one `size_t` argument and two `int` arguments and returns nothing.

```cpp
template <predicate<int, int> Matcher, invocable<size_t, int, int> MatchHandler>
void findMatches(span<const int> values1, span<const int> values2,
                 Matcher matcher, MatchHandler handler)
{ /* ... */ }
```

Both these implementations of `findMatches()` require two template type parameters, the type of the `Matcher` and `MatchHandler` callbacks, but thanks to function template argument deduction, calling them is the same as calling the earlier versions.

Using the abbreviated function template syntax, the `findMatches()` function template can be written even more elegantly as follows. Notice there is no longer an explicit template header, `template<...>`.

```cpp
void findMatches(span<const int> values1, span<const int> values2,
                 auto matcher, auto handler)
{ /* ... */ }
```

The matcher and handler parameters can again be constrained:

```cpp
void findMatches(span<const int> values1, span<const int> values2,
                 predicate<int, int> auto matcher, invocable<size_t, int, int> auto handler)
{ /* ... */ }
```

> NOTE The `findMatches()` function template or abbreviated function template is actually the recommended way to implement the function, instead of using explicit function pointer parameters.

It should be clear by now that callbacks allow you to write very generic and configurable code. It's exactly such use of callbacks that make many Standard Library algorithms (discussed in Chapter 20, "Mastering Standard Library Algorithms") so powerful.
