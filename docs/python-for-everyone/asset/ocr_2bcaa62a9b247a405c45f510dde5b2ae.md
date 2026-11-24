A function is a compound statement, which requires the statements in the body to be indented to the same level. Here is the complete function:

```
def cubeVolume(sideLength) :
    volume = sideLength ** 3
    return volume
```

# 5.2.2 Testing a Function

In the preceding section, you saw how to write a function. If you run a program containing just the function definition, then nothing happens. After all, nobody is calling the function.

In order to test the function, your program should contain

+   - The definition of the function.
+   - Statements that call the function and print the result.

Here is such a program:

```
def cubeVolume(sideLength) :
    volume = sideLength ** 3
    return volume

result1 = cubeVolume(2)
result2 = cubeVolume(10)

print("A cube with side length 2 has volume", result1)
print("A cube with side length 10 has volume", result2)
```

Note that the function returns different results when it is called with different arguments. Consider the call cubeVolume(2). The argument 2 corresponds to the sideLength parameter variable. Therefore, in this call, sideLength is 2. The function computes sideLength ** 3, or 2 ** 3. When the function is called with a different argument, say 10, then the function computes 10 ** 3.

# Syntax 5.1 Function Definition

![](bbox=[0.27, 0.655, 0.92, 0.92])