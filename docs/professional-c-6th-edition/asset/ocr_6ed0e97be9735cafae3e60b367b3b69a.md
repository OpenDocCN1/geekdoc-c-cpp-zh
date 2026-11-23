A function<R(ArgTypes ...)> can store a function that has a parameter list exactly matching ArgTypes and a return type exactly of type R. It can also store any other function that has a parameter list allowing it to be called with a set of ArgTypes arguments and returning a type that can be converted to R. For example, the func() function in the previous example could accept its first parameter by const int&, while nothing in main() needs to change:

```
void func(const int num, string_view str) { printf("%s({ }, { })\n", num, str); }
```

Thanks to class template argument deduction, you can simplify the creation of f1 as follows:

```
function f1 { func };
```

Of course, in the preceding example, it is possible to just use the auto keyword, which removes the need to specify the type of f1. The following definition for f1 works the same and is much shorter, but the compiler-deduced type of f1 is a function pointer, that is, void (*f1)(int, string_view) instead of an std::function:

```
auto f1 { func };
```

Because std::function types behave as function pointers, they can be passed to functions accepting callbacks. The original findMatches() implementation from earlier in this chapter defines two type aliases as function pointers. Those type aliases can be rewritten to use std::function, while everything else from that example remains the same:

```
// A type alias for a function accepting two integer values,
// returning true if both values are matching, false otherwise.
using Matcher = function<bool(int, int)>;
```

```
// A type alias for a function to handle a match. The first
// parameter is the position of the match.
// the second and third are the values that matched.
using MatchHandler = function<void(size_t, int, int)>;
```

Still, as mentioned earlier in this chapter, the recommended implementation for findMatches() uses a function template, instead of function pointers or std::function.

So, with all these examples, it looks like std::function is not really that useful; however, std::function really shines when you need to store a callback as a data member of a class. That's the topic of one of the exercises at the end of this chapter.

# std::move_only_function

std::function requires that the callable stored in it is copyable. To alleviate this, C++23 introduces the move-only std::move_only_function wrapper, also defined in <functional>, that can be used to wrap a move-only callable. Additionally, the move_only_function function allows you to explicitly mark its function call operator as const and/or noexcept. This is not possible with std::function, as its function call operator is always const.

The following code snippet demonstrates move_only_function. Assume the BigData class stores a lot of data. The BigDataProcessor functor processes the data in an instance of BigData. To avoid copying, this functor stores a unique_ptr to a BigData instance, which it gets through its constructor. The function call operator is marked as const for demonstration purposes and simply prints out some text. The main() function first creates a unique_ptr of a BigData instance, creates a