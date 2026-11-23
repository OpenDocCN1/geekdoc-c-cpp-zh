```
if constexpr(is_base_of_v<isDoable, T>) {
    t.doit();
} else {
    cout << "Cannot call doit()!" << endl;
}
}
```

You cannot accomplish this using a normal if statement! With a normal if statement, both branches need to be compiled, and this will fail if you supply a type T that is not derived from IsDoable. In that case, the line t.doit() will fail to compile. However, with the constexpr if statement, if a type supplied is not derived from IsDoable, then the line t.doit() won't even be compiled!

Note also the use of the [[maybe_unused]] attribute, introduced in C++17. Because the line t.doit() is not compiled if the given type T is not derived from IsDoable, the parameter t won't be used in that instantiation of call_doIt(). Most compilers give a warning or even an error if you have unused parameters. The attribute prevents such warnings or errors for the parameter t.

Instead of using the is_base_of type trait, you can also use the new C++17 is_invocable trait, which determines whether or not a given function can be called with a given set of arguments. Here is an implementation of call_doIt() using the is_invocable trait:

```
template<typename T>
void call_doIt(const T& t [[maybe_unused]])
{
    if constexpr(is_invocable_v<decltype(&IsDoable::doit), T>) {
        t.doit();
    } else {
        cout << "Cannot call doit()!" << endl;
    }
}
```

# Logical Operator Traits

There are three logical operator traits: conjunction, disjunction, and negation. Variable templates, ending with _v, are available as well. These traits accept a variable number of template type parameters, and can be used to perform logical operations on type traits, as in this example:

```
cout << conjunction_v<is_integral<int>, is_integral<short>> << " ";
cout << conjunction_v<is_integral<int>, is_integral<double>> << " ";
cout << disjunction_v<is_integral<int>, is_integral<double>> << " ";
cout << negation_v<is_integral<int>> << " ";
```

The output is as follows:

```
1 0 1 0
```

# Metaprogramming Conclusion

As you have seen in this section, template metaprogramming can be a very powerful tool, but it can also get quite complicated. One problem with template metaprogramming, not mentioned before, is that everything happens at compile time so you cannot use a debugger to pinpoint a problem.