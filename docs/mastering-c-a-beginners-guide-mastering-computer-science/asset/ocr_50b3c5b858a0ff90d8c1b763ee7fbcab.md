will create a multicast delegate that will call all three functions once it is called. In the end, you see how you can create an expression and implement it. In the last statement, the result of the expression action – goodbye is a function mix in action without the Goodbye function.

# C# Functional Programming

Now, we can move on to some functional programming examples. The fact that functions can be passed as arguments enables us to develop very generic constructions. As an example, imagine that you want to create a generic function that determines the number of objects in some array that satisfies some conditions. The following example shows how this function can be implemented.6

```
public static int Count<T>(T[] arr,
Predicate<T> condition)
{
    int counter = 0;
    for (int i = 0; i < arr.Length; i++)
    if (condition(arr[i]))
        counter++;
    return counter;
}
```

In this function, we are counting the elements in the array that satisfies the condition. Code that determines whether the condition is satisfied is not hard-coded in the function, and it is passed as an argument (predicate). This function