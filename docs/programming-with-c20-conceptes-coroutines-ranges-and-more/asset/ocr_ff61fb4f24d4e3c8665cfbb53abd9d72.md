We can also have a lambda that takes multiple parameters, all of the same template-parameter-type. Just like with regular templates. The syntax is the same as for other templates, except that we do not need to spell out the template. The template-head itself comes after the capture list:

```
template<typename KEY, typename VALUE>
using MapSortedByIsbn =
    std::map<KEY,
             VALUE,
             decltype([]<typename T>
                       (const T& a,
                        const T& b) { return a.isbn > b.isbn; })>>;
```

As you can see, with the template-head we can define a template parameter T and use it for both parameters of the lambda, a and b. Now both parameters must be of the same type. The compiler checks it and we as users can see it when looking up the definition.

# 7.4.2 Variadic lambda arguments

There is more. Since we now have a template-head, we can apply the usual powers of templates to lambdas. Suppose we have a generic lambda that has a variadic number of arguments. Correct, this works for C++14's generic lambdas as well. Remember, under the hood they are templates. The auto-parameter is a hint for that. This variadic generic lambda should now forward its arguments to another function. Why? Because we need to insert another argument first, and then the passed arguments: a technique for lambdas, which is often referred to as a partial application.

Let's write a print function for a vehicle that allows the steering and brake system to log diagnostics. We make this print function a variadic template, taking an arbitrary number of arguments. This function can be used directly. However, to identify the log source, steering or brake system, we want to insert the origin as the first argument. The straightforward solution would be to write the origin we need as the first argument of each print invocation. That works, but hides some risks.

In the simplest solution, we repeatedly duplicate the origin name. There is a non-zero potential that people end up spelling the origin differently. A mitigation would be to create a global variable, for example, originSteering, with the origin inside so