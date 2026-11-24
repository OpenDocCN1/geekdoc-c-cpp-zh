
ments during construction, the captures of which are not available in an unevaluated context.

## 7.4 Lambdas in generic code

Now, a book publisher might do more than just books. They also publish magazines and other material, all with an ISBN. As they are different publishing types, we like to have different types for them. Instead of having just Book, we like to also have say Magazine:

```cpp
struct Magazine {
    std::string name;
    std::string isbn;
};
```

With that additional type, a new use-case is to have a more generic map that works with Book and Magazine such that the following code works.

```cpp
const Book effectiveCpp{"Effective C++", "978-3-16-148410-0"};
const Book fpCpp{"Functional Programming in C++",
                 "978-3-20-148410-0"};

const Magazine ix{"IX", "978-3-16-148410-0"};
const Magazine overload{"overload", "978-3-20-148410-0"};

const Price normal{34.95};
const Price reduced{24.95};

MapSortedByIsbn<Book, Price> book2Price{{effectiveCpp, normal},
                                         {fpCpp, normal}};
MapSortedByIsbn<Magazine, Price> magazine2Price{
    {ix, reduced},
    {overload, normal}
};
```

Making the code in Listing 7.11 possible requires some updates to MapBookSortedByIsbn as it currently only works with books. To make MapBookSortedByIsbn more flexible, one part is requiring the type of the key as a template argument. With that, we can reflect this new flexibility in a new name, renaming MapBookSortedByIsbn to MapSortedByIsbn, as we can now create a map for Book and Magazine:

There is a second part we need to change to make the code compile, the compare lambda. In the previous versions, it took two arguments, both of type Book. Needless to say, that will not compile with Magazine as the type. To make the previous version work, we can fall back to C++14 generic lambdas. By making the former Book parameters auto, the code compiles:

```cpp
template<typename KEY, typename VALUE>
using MapSortedByIsbn = std::map<
KEY,
VALUE,
decltype([](const auto& a,
const auto& b) { return a.isbn > b.isbn; }>);
```

## 7.1 C++14: Generic lambdas

Generic lambdas are a C++14 feature. They allow auto as a parameter-type. Lambdas were the only place where auto was valid as a parameter-type prior to C++20. It essentially generates a templated call-operator, where each auto-parameter becomes a template-type parameter, and by that allows the lambda to be invoked with any type.

### 7.4.1 Lambdas with templated-head

The version we created in the last section works and is fine so far. Yet, there is something more to improve. We previously defined the two parameters the compare lambda takes to be of the same type, Book. Now they are both auto and with that can be independent types. The std::map will not instantiate them with different types, but the code can give a different impression. There are ugly workarounds with decltype to make both parameters of the same type. Don’t do this. We can also decide to move away from the lambda and use a function-template instead. There we can express that the two parameters must be of the same type.

C++20 adds the ability to lambdas to have a template-head, like functions or methods. This enables us to provide not only type-parameters but also NTTP for a lambda.

We can also have a lambda that takes multiple parameters, all of the same template-parameter-type. Just like with regular templates. The syntax is the same as for other templates, except that we do not need to spell out the template. The template-head itself comes after the capture list:

```cpp
template<typename KEY, typename VALUE>
using MapSortedByIsbn =
    std::map<KEY,
             VALUE,
             decltype([]<typename T>
                      (const T& a,
                       const T& b) { return a.isbn > b.isbn; }>));
```

As you can see, with the template-head we can define a template parameter T and use it for both parameters of the lambda, a and b. Now both parameters must be of the same type. The compiler checks it and we as users can see it when looking up the definition.

### 7.4.2 Variadic lambda arguments

There is more. Since we now have a template-head, we can apply the usual powers of templates to lambdas. Suppose we have a generic lambda that has a variadic number of arguments. Correct, this works for C++14's generic lambdas as well. Remember, under the hood they are templates. The auto-parameter is a hint for that. This variadic generic lambda should now forward its arguments to another function. Why? Because we need to insert another argument first, and then the passed arguments: a technique for lambdas, which is often referred to as a partial application.

Let's write a print function for a vehicle that allows the steering and brake system to log diagnostics. We make this print function a variadic template, taking an arbitrary number of arguments. This function can be used directly. However, to identify the log source, steering or brake system, we want to insert the origin as the first argument. The straightforward solution would be to write the origin we need as the first argument of each print invocation. That works, but hides some risks.

In the simplest solution, we repeatedly duplicate the origin name. There is a non-zero potential that people end up spelling the origin differently. A mitigation would be to create a global variable, for example, originSteering, with the origin inside so that this variable can then be used. Better, but now we have a global variable, which has its own drawbacks, such as order of initialization. Plus, print can still be invoked without an origin. You do want to take a bet that there was only one place where this happened, when you got a trace and needed to identify where it came from? In my experience, chances are high that there is more than one place.

```cpp
 Passing differently spelled origins
 print("Steering's", "angle's", 90);
 print("steering's", "angle's", 75);

 Declaring a global variable for the steering origin
 static const auto originSteering("Steering's");

 Ok, use of the global variable
 print(originSteering, "angle's", 90);

 Passing steering instead of Steering
 print("steering's", "angle's", 75);
```

All these approaches come with drawbacks. Even with a global variable for an origin, users can still pass a plain string. The API of print is not obvious. This holds even in the case where a user passes the global origin variable, is the second parameter still part of an origin, or is it part of the log message? Here lambdas can be a solution.

```cpp
 auto getNamedLogger(const std::string origin)
 {
     return [=](auto... args) {
         print(origin,
             Forward the arguments using decltype to retrieve the type
             std::forward<decltype(args)>(args)...);
     };
 }
```

### Perfect forwarding

Since we have move-operations with C++11, we can perfect forward objects. The term comes down to the fact that copies, and with that, potential allocations and deallocations, are reduced, either for temporary objects, or for objects we no longer intend to use.

As you can see, we have a function getNamedLogger which takes the origin as an argument and returns a generic variadic lambda that captures the origin as a copy. That way, a user can create a named logger, pass the origin and can later invoke the returned object with a different number of arguments. The origin is always printed first. To make this solution more efficient, we can use perfect forwarding inside the lambda that getNamedLogger returns. We don’t have to, but we can avoid some copies of strings or other resource-intensive objects when we forward them, saving additional allocations and copies. The example Listing 7.15 on page 212 is a possible C++17 implementation, which uses perfect forwarding.

Now, getNamedLogger can be used by calling getNamedLogger with, for example, "Steering" as parameter to create a logger for the steering gear. We store the result in an auto-variable steeringLogger. After that, we can use and invoke steeringLogger like a regular function. We can pass one or multiple values, which are processed by the print function inside the lambda getNamedLogger has created for us. The plus is that users refer to the variables steeringLogger and brakeLogger without the need to know about getNamedLogger and what value to pass as origin for which system.

```cpp
// Logger for steering
auto steeringLogger = getNamedLogger("Steering"s);
// Logger for brakes
auto brakeLogger = getNamedLogger("Brake"s);

steeringLogger("angle"s, 90); // Log a steering-related message
```

### 7.4.3 Forwarding variadic lambda arguments

Remember, that auto stands for a template parameter. We can apply decltype on it to get back the type and supply this to std::forward. Admittedly it is a small price
