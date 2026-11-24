```
del += new MyDelegate(() =>
{
    count++;
    // Perform operation using count variable.
    ...
});
}
```

In the preceding code example, if the **myMethod** method did not instantiate the **del** delegate, when the method completed normally, the count variable would become eligible for garbage collection. However, if any references to the **del** delegate exist when the method completes, the count variable will remain. When all references to the **del** delegate are removed, the garbage collector will mark the count variable for collection. In this case, the data is an integer field that uses very few resources; however, a lambda expression can use an object of any type that is in scope when the expression is defined. If the object is large and uses a lot of resources, this may not be desirable or intended. You should consider carefully whether it is strictly necessary before you reference variables that are defined outside the scope of a lambda expression.

**Question:** If you reference an open database connection in a lambda expression, which would normally go out of scope at the end of the method that defines the expression, what happens to the database connection when the method completes?