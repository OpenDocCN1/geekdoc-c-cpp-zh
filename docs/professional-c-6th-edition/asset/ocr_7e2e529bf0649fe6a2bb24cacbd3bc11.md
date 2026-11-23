By using function pointers, a single function, `findMatches()`, can be customized to different uses based on functions/callbacks passed in as arguments.

# findMatches() As a Function Template

You don't need to use explicit function pointer parameters for `findMatches()` to accept callback parameters. Instead, you can convert `findMatches()` to a function template. The only changes needed are to remove the `Matcher` and `MatchHandler` type aliases and to make `findMatches()` a function template. The changes are highlighted:

```
```cpp
template <typename Matcher, typename MatchHandler>
void findMatches(span<const int> values1, span<const int> values2,
                 Matcher matcher, MatchHandler handler)
{ /* ... */ }
```
```

Better yet is the following constrained function template. The `Matcher` template type parameter is constrained (see Chapter 12, "Writing Generic Code with Templates") with `predicate<int, int>` to make sure the user supplies a callable that can be called with two `int` arguments and returns a Boolean. Similarly, the `MatchHandler` template type parameter is constrained to callbacks that can be called with one `size_t` argument and two `int` arguments and returns nothing.

```
```cpp
template <predicate<int, int> Matcher, invocable<size_t, int, int> MatchHandler>
void findMatches(span<const int> values1, span<const int> values2,
                 Matcher matcher, MatchHandler handler)
{ /* ... */ }
```
```

Both these implementations of `findMatches()` require two template type parameters, the type of the `Matcher` and `MatchHandler` callbacks, but thanks to function template argument deduction, calling them is the same as calling the earlier versions.

Using the abbreviated function template syntax, the `findMatches()` function template can be written even more elegantly as follows. Notice there is no longer an explicit template header, `template<...>`.

```
```cpp
void findMatches(span<const int> values1, span<const int> values2,
                 auto matcher, auto handler)
{ /* ... */ }
```
```

The matcher and handler parameters can again be constrained:

```
```cpp
void findMatches(span<const int> values1, span<const int> values2,
                 predicate<int, int> auto matcher, invocable<size_t, int, int> auto handler)
{ /* ... */ }
```
```

> NOTE The `findMatches()` function template or abbreviated function template is actually the recommended way to implement the function, instead of using explicit function pointer parameters.

It should be clear by now that callbacks allow you to write very generic and configurable code. It's exactly such use of callbacks that make many Standard Library algorithms (discussed in Chapter 20, "Mastering Standard Library Algorithms") so powerful.