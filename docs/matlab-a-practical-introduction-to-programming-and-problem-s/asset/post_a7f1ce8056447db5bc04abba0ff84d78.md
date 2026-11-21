
## QUICK QUESTION!

Determine what the following function accomplishes:

```matlab
function logresult = yyy(vec)
% Q3 for you - what does this do?
count = 0;
for i = 1:length(vec)
    if vec(i) ~= 0
        count = count + 1;
    end
end
if count == length(vec)
    logresult = logical(1);
else
    logresult = logical(0);
end
end
```

```matlab
>> yyy([1 1 1])
ans =
1
>> vec1 = 1:5;
>> yyy(vec1)
ans =
1
>> vec2 = [1 0 1 1] ;
>> yyy(vec2)
ans =
0
```

Answer: The output produced by this function is the same as the all function.

To be able to vectorize code in MATLAB, there are several important features to keep in mind:

- Scalar and array operations
- Logical vectors
- Built-in functions
- Preallocation of vectors

There are many functions in MATLAB that can be utilized instead of code that uses loops and selection statements. These functions have been demonstrated already but it is worth repeating them to emphasize their utility:

- **sum and prod**: Find the sum or product of every element in a vector, or column in a matrix.
- **cumsum and cumprod**: Return a vector or matrix of the cumulative (running) sums or products.
- **min and max**: Find the minimum value in a vector, or in every column of a matrix.
- **any, all, find**: Work with logical expressions.
- **"is" functions such as isletter and isequal**: return logical values.

## PRACTICE 5.2

Vectorize the following:

```matlab
i = 0;
for inc = 0: 0.5: 3
    i = i + 1;
    myvec(i) = sqrt(inc);
end
---------------------------------------
[r c] = size(mat);
newmat = zeros(r,c);
for i = 1:r
    for j = 1:c
        newmat(i,j) = sign(mat(i,j));
    end
end
```

## QUICK QUESTION!

If we have a vector vec that erroneously stores negative values, how can we eliminate those negative values? Answer: One method is to determine where they are and delete these elements:

```matlab
>> vec = [11 -5 33 2 8 -4 25];
>> neg = find(vec < 0)
neg =
  2   6
```

```matlab
>> vec(neg) = []
vec =
  11  33   2   8  25
```

Alternatively, we can just use a logical vector rather than find:

```matlab
>> vec = [11 -5 33 2 8 -4 25];
>> vec(vec < 0) = []
vec =
  11  33   2   8  25
```

## PRACTICE 5.3

Modify the result seen in the previous Quick Question. Instead of deleting the "bad" elements, retain only the "good" ones. (Hint: Do it two ways, using find and using a logical vector with the expression vec > 0)

There are several other functions that can be useful in vectorizing code, including diff and meshgrid. The function diff returns the differences between consecutive elements in a vector. An example follows:

```matlab
>> diff([4 7 15 32])
ans =
  3   8  17
```

```matlab
>> diff([4 7 2 32])
ans =
3 -5 30
```

For a vector v with a length of n, the length of diff(v) will be n - 1.

As an example, a vector that stores a signal can contain both positive and negative values. (For simplicity, we will assume no zeroes, however.) For many applications it is useful to find the zero crossings, or where the signal goes from being positive to negative or vice versa. This can be accomplished with vectorized code, using the functions sign, diff, and find.

```matlab
>> vec = [0.2 -0.1 -0.2 -0.1 0.1 0.3 -0.2];
>> sv = sign(vec)
sv =
1 -1 -1 -1 1 1 -1
```

```matlab
>> dsv = diff(sv)
dsv =
-2 0 0 2 0 -2
```

```matlab
>> find(dsv)
ans =
1 4 6
```

This shows that the signal crossings are between elements 1 and 2, 4 and 5, and 6 and 7.

The meshgrid function receives as input arguments two vectors, and returns as output arguments two matrices that can specify the x and y coordinates of points in images, or can be used to calculate functions on two variables x and y. For example, the x and y coordinates of a 2 x 3 image would be specified by the coordinates:

```
(1,1) (2,1) (3,1)
(1,2) (2,2) (3,2)
```

The matrices that separately specify the coordinates are created by the meshgrid function:

```matlab
>> [x y] = meshgrid(1:3,1:2)
x =
1 2 3
1 2 3
y =
1 1 1
2 2 2
```

As an example, let's say we want to evaluate a function f of two variables x and y:

f(x, y) = 2*x + y

where x ranges from 1 to 4 and y ranges from 1 to 3. We could use nested for loops to accomplish this. Using meshgrid, however, we can use vectorized code instead of nested loops:

```matlab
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

```matlab
>> f = 2*x + y
f =
     3     5     7     9
     4     6     8    10
     5     7     9    11
```

## 5.6 TIMING

MATLAB has built-in functions that determine how long it takes code to execute. One set of related functions is tic/toc. These functions are placed around code, and will print the time it took for the code to execute. The function tic essentially turns a timer on, and then toc evaluates the timer and prints the result. The following is a script that illustrates these functions.

```matlab
fortictoc.m
tic
mysum = 0;
for i = 1:1:2000000
    mysum = mysum + i;
end
toc
```

```matlab
>> fortictoc
Elapsed time is 0.088591 seconds.
```

Here is an example of a script that demonstrates how much preallocating a vector speeds up the code.

> Note
> When using timing functions such as tic/toc, be aware that other processes running in the background (e.g., any web browser) will affect the speed of your code.

```matlab
tictocprealloc.m
% This shows the timing difference between
% preallocating a vector vs. not
clear
disp('No preallocation')
tic
for i = 1:10000
    x(i) = sqrt(i);
end
toc
disp('Preallocation')
tic
y = zeros(1,10000);
for i = 1:10000
    y(i) = sqrt(i);
end
toc
```

```matlab
>> tictocprealloc
No preallocation
Elapsed time is 0.070526 seconds.
Preallocation
Elapsed time is 0.001177 seconds.
```

## QUICK QUESTION!

Preallocation can speed up code, but to preallocate it is necessary to know the desired size. What if you do not know the eventual size of a vector (or matrix)? Does that mean that you have to extend it rather than preallocating? Answer: If you know the maximum size that it could possibly be, you can preallocate to a size that is larger than necessary, then delete the “unused” elements. To do that, you would have to count the number of elements that are actually used. For example, if you have a vector vec that has been preallocated, and a variable count that stores the number of elements that were actually used, this will trim the unnecessary elements:

```matlab
vec = vec(1:count)
```

## SUMMARY

## Common Pitfalls

- Attempting to use an array of double 1s and 0s to index into an array (must be logical, instead).
- Forgetting that for array operations based on multiplication, the dot must be used in the operator. In other words, for multiplying, dividing by, dividing into, or raising to an exponent term by term, the operators are .*, ./, .\, and .^.
- Attempting to use | or && with arrays. Always use | and & when working with arrays; || and && are only used with scalars.

## Programming Style Guidelines

- Vectorize code whenever possible. If it is not necessary to use loops in MATLAB, don't!

- Use the array operators .^, .*, ./, .\ and .^ in functions so that the input arguments can be arrays and not just scalars.

- Use true instead of logical(1) and false instead of logical(0), especially when creating vectors or matrices.

| any | isequal | tic |
| --- | --- | --- |
| all | diff | toc |
| find | meshgrid | |

| array operators .^, .*, ./, .\ elementwise or for matrices | elementwise and for matrices & |
| --- | --- |

## Exercises

- 1. The following code was written by somebody who does not know how to use MATLAB efficiently. Rewrite this as a single statement that will accomplish exactly the same thing for a matrix variable mat (eg, vectorize this code):

```matlab
[r c] = size(mat);
for i = 1:r
    for j = 1:c
        mat(i,j) = mat(i,j) * 2;
    end
end
```

- 2. Vectorize this code! Write one assignment statement that will accomplish exactly the same thing as the given code (assume that the variable vec has been initialized):

```matlab
result = 0;
for i = 1:length(vec)
    result = result + vec(i);
end
```

- 3. Vectorize this code! Write one assignment statement that will accomplish exactly the same thing as the given code (assume that the variable vec has been initialized):
