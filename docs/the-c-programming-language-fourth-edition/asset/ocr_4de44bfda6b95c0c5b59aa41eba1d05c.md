```
};
```

```
constepr int x7 = Fac<7>::value;
```

For a more realistic example, see §28.5.2.

# 28.3.3 When to Use Metaprogramming

Using the control structures described here, you can compute absolutely everything at compile time (translation limits permitting). The question remains: Why would you want to? We should use these techniques if and when they yield cleaner, better-performing, and easier-to-maintain code than alternative techniques. The most obvious constraint on metaprogramming is that code depending on compiled uses of templates can be hard to read and very hard to debug. Nontrivial uses of templates can also impact compile times. If you have a hard time understanding what is going on in code requiring complicated patterns of instantiation, so might the compiler. Worse still, so may the programmer who gets to maintain your code.

Template metaprogramming attracts clever people:

+   • Partly, that's because metaprogramming allows us to express things that simply can't be done at the same level of type safety and run-time performance. When the improvements ptg10564057 are significant and the code maintainable, these are good – sometimes even compelling – reasons.

+   • Partly, that's because metaprogramming allows us to show off our cleverness. Obviously, that is to be avoided.