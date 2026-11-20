and place the result in some other variable. An example is shown in the following listing³

```
MyFunction f = Math.Sin;
double y = f(4); //y=sin(4)
f = Math.Exp;
y = f(4); //y=exp(4)
```

Instead of firmly typed delegates, you can definitely use generic function types Func<T1, T2, T3, ..., Tn, Tresult> where T1, T2, T3, ...Tn are types of the arguments (used if the function has some arguments), and Result is the return type. An example equivalent to the previous code is shown in the following listing:

```
Func<double, double> f = Math.Sin;
double y = f(4); //y=sin(4)
f = Math.Exp;
y = f(4); //y=exp(4)
```

You can either define your named delegates or use generic types. Besides Func, you have two similar generic types:

+   - Predicate<T1, T2, T3, ...Tn> that represents a function that returns a true/false value – equivalent to Func<T1, T2, T3, ...Tn, bool>
+   - Action<T1, T2, T3, ...Tn> that represents a procedure that does not return any value – equivalent to Func<T1, T2, T3, ...Tn, void>