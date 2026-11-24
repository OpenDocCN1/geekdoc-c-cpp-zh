```
auto reduce = [] (list<int> L, int f(int, int), int s) {
    // the initial value of s should be the identity element for f
    for (auto e : L) {
        s = f(e, s);
    }
    return s;
};
...
int sum = reduce(my_list, [] (int a, int b)return a+b;, 0);
int product = reduce(my_list, [] (int a, int b)return a+b;, 1);
```

Here the auto keyword allows us to omit what would have been a rather daunting indication of type:

```
int (*reduce) (list<int>, int (*)(int, int), int) = ...
= [] (list<int> L, int f(int, int), int s){...
```

C++ in fact goes one step further, with a decltype keyword that can be used to match the type of any existing expression. The decltype keyword is particularly handy in templates where it is sometimes impossible to provide an appropriate static type name. Consider, for example, a generic arithmetic package, parameterized by operand types A and B:

```
template <typename A, typename B>
...
A a; B b;
decltype(a + b) sum;
```

Here the type of sum depends on the types of A and B under the C++ coercion rules. If A and B are both ints, for example, then sum will be an int. If one of A and B is double and the other is int, then sum will be a double. With appropriate (user-provided) coercion rules, sum might be inferred to have a complex (real + imaginary) or arbitrary-precision ("bignum") type.

# 7.2.4 Type Checking in ML

The most sophisticated form of type inference occurs in the ML family of functional languages, including Haskell, F#, and the OCaml and SML dialects of ML itself. Programmers have the option of declaring the types of objects in these languages, in which case the compiler behaves much like that of a more traditional statically typed language. As we noted near the beginning of Section 7.1, however, programmers may also choose not to declare certain types, in which case the compiler will infer them, based on the known types of literal constants, the explicitly declared types of any objects that have them, and the syntactic structure