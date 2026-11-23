In this example, RetType should be the type of the expression t1+t2, but you don't know this because you don't know what T1 and T2 are.

As discussed in Chapter 1, since C++14 you can ask the compiler to automatically deduce the return type for a function. So you can simply write add() as follows:

```
template <typename T1, typename T2>
auto add(const T1& t1, const T2& t2) { return t1 + t2; }
```

However, using auto to deduce the type of an expression strips away reference and const qualifiers, while decltype does not strip those. This stripping is fine for the add() function template because operator+ usually returns a new object anyway, but this stripping might not be desirable for certain other function templates, so let's see how you can avoid it.

Before continuing with the function template examples, however, let's first look at the differences between auto and decltype using a non-template example. Suppose you have the following function:

```
const std::string message ( "Test" );
const std::string& getString() { return message; }
```

You can call getString() and store the result in a variable with the type specified as auto as follows:

```
auto s1 { getString() };
```

Because auto strips reference and const qualifiers, s1 is of type string, and thus a copy is made. If you want a reference-to-const, you can explicitly make it a reference and mark it const as follows:

```
const auto& s2 { getString() };
```

An alternative solution is to use decltype(), which does not strip anything:

```
decltype(getString()) s3 { getString() };
```

In this case, s3 is of type const strings; however, there is code duplication because you need to specify getString() twice, which can be cumbersome when getString() is a more complicated expression. This is solved with decltype(auto):

```
decltype(auto) s4 { getString() };
```

s4 is also of type const string&.

So, with this knowledge, we can write our add() function template using decltype(auto) to avoid stripping any const and reference qualifiers:

```
template <typename T1, typename T2>
decltype(auto) add(const T1& t1, const T2& t2) { return t1 + t2; }
```

Before C++14—that is, before function return type deduction and decltype(auto) were supported—the problem was solved using decltype( expression ), introduced with C++11. For example, you would think you could write the following:

```
template <typename T1, typename T2>
decltype(t1+t2) add(const T1& t1, const T2& t2) { return t1 + t2; }
```