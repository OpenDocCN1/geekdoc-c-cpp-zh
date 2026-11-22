Generator functions are defined like regular functions except that they use a yield statement in place of a return statement. Here's an example that yields the cube of each number in a sequence:

```
```python
In [63]: def cubes(my_number):
    ...
    for i in range(1, my_range + 1):
        yield i**3

In [64]: ...
```
```

Whereas the return statement ends and exits a function, the yield statement suspends the function's execution and sends a value back to the caller. Later, the function can resume where it left off. When a generator reaches its end, it's "empty" and can't be called again.

If you try to call a generator function and pass it an argument in the same manner as a regular function, you might be surprised by the result:

```
```python
In [65]: cubes(5)

Out[65]: <generator object cubes at 0x0000017FE06834A0>
```
```

The issue here is that the function returned a type of iterator called a generator object. This object won't begin executing its code until you request elements from it, for example, by using it in a for loop or by calling the built-in next() function.

Here's an example that creates a generator object (cube_gen) and then uses next() to get the next value from it. Behind the scenes, the generator pauses after each call to the next() function and resumes when the function is called again. This continues until the generator object is exhausted and raises a StopIteration exception:

```
```python
In [66]: cube_gen = cubes(5)

In [67]: next(cube_gen)
Out[67]: 1

In [68]: next(cube_gen)
Out[68]: 8

In [69]: next(cube_gen)
Out[69]: 27

In [70]: next(cube_gen)
Out[70]: 64

In [71]: next(cube_gen)
Out[71]: 125

In [72]: next(cube_gen)
Traceback (most recent call last):
```
```