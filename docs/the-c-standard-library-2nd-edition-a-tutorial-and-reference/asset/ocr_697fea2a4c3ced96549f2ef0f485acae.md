Here, the statement

```
transform (coll11.cbegin(),coll11.cend(), // source
back_inserter(coll12), // destination
bind(multiplies<int>(),_,1,10)); // operation
```

transforms all elements of *coll11* into *coll12* (inserting) while multiplying each element by 10. To define the corresponding operation, `bind()` is used, which allows you to compose high-level function objects out of low-level function objects and placeholders, which are numeric identifiers that start with an underscore. By specifying

```
bind(multiplies<int>(),_,1,10)
```

you define a function object that multiplies a first passed argument with 10.

You could also use such a function object to multiply any value by 10. For example, the following statements write `990` to the standard output:

```
auto f = bind(multiplies<int>(),_,1,10);
cout << f(99) << endl;
```

This function object is passed to `transform()`, which is expecting as its fourth argument an operator that takes one argument; namely, the actual element. As a consequence, `transform()` calls "multiply by 10" for each actual element and inserts the result into *coll12*, which means that afterward *coll12* contains all values of *coll11* multiplied by 10.

Similarly, in

```
replace_if (coll2.begin(),coll2.end(), // range
bind(equal_to<int>(),_,1,70), // replace criterion
42); // new value
```

the following expression is used as a criterion to specify the elements that are replaced by 42:

```
bind(equal_to<int>(),_,1,70)
```

Here, `bind()` calls the binary predicate `equal_to` with the passed first parameter as first argument and `70` as second argument. Thus, the function object specified via `bind()` yields `true` if a passed argument (element of *coll12*) is equal to `70`. As a result, the whole statement replaces each value equal to `70` by `42`.

The last example uses a combination of binders, where

```
bind(logical_and<bool>(),_
bind(greater_equal<int>(),_,1,50),
bind(less_equal<int>(),_,1,80))
```

specifies for a parameter *x* the unary predicate "*x*> =50 &&*x*< =80." This example demonstrates that you can use nested `bind()` expressions to describe even more complicated predicates and function objects. In this case, `remove_if()` uses the function object to remove all values between 50 and 80 out of the collection. In fact, `remove_if()` changes only the order and returns the new end, whereas *coll12*. `erase()` deletes the "removed" elements out of *coll12* (see Section 6.7.1, page 218, for details).