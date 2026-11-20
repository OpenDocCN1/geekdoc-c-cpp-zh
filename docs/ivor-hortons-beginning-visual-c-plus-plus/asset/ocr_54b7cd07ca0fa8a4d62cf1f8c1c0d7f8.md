```
double values[] = { 2.5, -3.5, 4.5, -5.5, 6.5, -7.5 };
vector<double> data(values, values+6);
vector<double> cubes(data.size());
transform(data.begin(), data.end(), cubes.begin(),
        [](double x){ return x*x*x; } );
```

The last statement uses the `transform()` operation to calculate the cubes of the elements in the vector `data` and store the result in the vector `cubes`. The lambda expression is the last argument to the `transform()` function:

```
[](double x) { return x*x*x; }
```

The opening square brackets are called the **lambda introducer**, because they mark the beginning of the lambda expression. There's a bit more to this, but I'll come back to that a little later in this chapter.

The lambda introducer is followed by the lambda parameter list between parentheses, just like a normal function. In this case, there's just a single parameter, `x`. There are restrictions on the lambda parameter list, compared to a regular function: You cannot specify default values for the parameters to a lambda expression, and the parameter list cannot be of a variable length.

Finally, in the example, you have the body of the lambda expression between braces, again just like a normal function. In this case the body is just a single `return` statement, but in general, it can consist of as many statements as you like, just like a normal function. I'm sure you have noticed that there is no return type specification. When the body of the lambda expression is a single return statement that returns a value in the body, the return type defaults to that of the value returned. Otherwise, the default return type is `void`. Of course, you can specify the return type. To specify the return type you would write the lambda expression like this:

```
[](double x)->double { return x*x*x; }
```

The type `double` following the arrow specifies the return type as such.

If you wanted to output the values calculated, you could do so in the lambda expression, like this:

```
[](double x)->double {
    double result(x*x*x);
    cout << result << " ";
    return result;
}
```

This just extends the body of the lambda to provide for writing the value that is calculated to the standard output stream. In this case, the return type must be specified because the default return type would be `void`.

# The Capture Clause

The lambda introducer can contain a **capture clause** that determines how the body of the lambda can access variables in the enclosing scope. In the previous section, the lambda expression had nothing between the square brackets, indicating that no variables in the enclosing scope can be