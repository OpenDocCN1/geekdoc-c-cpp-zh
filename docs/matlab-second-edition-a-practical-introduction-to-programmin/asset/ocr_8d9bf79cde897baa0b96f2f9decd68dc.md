As an example, let's say we want to evaluate a function f of two variables x and y:

```
f(x, y) = 2*x + y
```

where x ranges from 1 to 4 and y ranges from 1 to 3. We could use nested for loops to accomplish this. Using meshgrid, however, we can use vectorized code instead of nested loops:

```
>> [x y] = meshgrid(1:4,1:3)
x =
     1     2     3     4
     1     2     3     4
     1     2     3     4
y =
     1     1     1     1
     2     2     2     2
     3     3     3     3
```

```
>> f = 2*x + y
f =
     3     5     7     9
     4     6     8    10
     5     7     9    11
```

# 5.6 TIMING

MATLAB has built-in functions that determine how long it takes code to execute. One set of related functions is tic/toc. These functions are placed around code, and will print the time it took for the code to execute. The function tic essentially turns a timer on, and then toc evaluates the timer and prints the result. The following is a script that illustrates these functions.

```
fortictoc.m
tic
mysum = 0;
for i = 1:10000000
    mysum = mysum + i;
end
toc
```

```
>> fortic toc
Elapsed time is 0.088591 seconds.
```

Here is an example of a script that demonstrates how much preallocating a vector speeds up the code.

> Note
> When using timing functions such as tic/ toc, be aware that other processes running in the background (e.g., any web browser) will affect the speed of your code.