```
if (px < 0):
    err = ValueError("Negative price provided")
    raise err
```

We can see that the raise keyword is used to throw, or raise the exception. In this case, the exception type being raised is a ValueError, however, there are many other types of exceptions we could also raise.

# 4.4.12 Recursive Functions

Python supports recursive functions, which are functions that call themselves. When writing a recursive function, the idea is that each successive call within the recursive function should simplify the calculation until it ultimately reaches a point where the calculation is tractable and the function can return a value. A simple example of a recursive function is one that computes a number's factorial, as shown here:

```
def recur_factorial(n):
    if n == 1:
        return n
    else:
        return n*recur_factorial(n-1)
```

As we can see, the recur.factorial function is called within its own body, but that it is called with increasingly small values of n until it reaches n = 1 where a value is returned.

When we write recursive functions, we need to make sure that all paths of the calculation reach an end-point. In the example above, we can see this will happen when the value passed to the function reaches one. If that condition was removed from the function, then the function would never reach an exit condition and the recursion would be infinite. Most programming languages, including Python, have a limit to the depth of recursion that is allowed in order to prevent this type of infinite recursion. This means that the code would generate an exception related to maximum recursion depth rather than running indefinitely.

# 4.4.13 Plotting/Visualizations

As previously mentioned, one of the many advantages of Python is the wide universe of open-source built-in packages. Among these, there are libraries/modules that facilitate visualizing and plotting data in various forms. As a quant this will be a common task. Once a model has been created and calibrated to real data, the results will need to be presented. Generally, visualization and plotting tools can help us convey the message from our model and summarize the results. Additionally, these plotting tools are extremely useful when working with and validating input data. We will explore how some of the visualizations can be used in this context in chapter 6.

The matplotlib module, in particular, contains many useful plotting functions. More information on this module can be found in [132]. This module has functions for many different types of plots, including: