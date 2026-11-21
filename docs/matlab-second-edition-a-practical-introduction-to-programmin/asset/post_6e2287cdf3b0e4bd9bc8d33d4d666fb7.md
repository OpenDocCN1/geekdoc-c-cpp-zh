
The inner function can be in any part of the body of the outer function so there may be parts of the body of the outer function before and after the inner function. There can be multiple inner functions.

The scope of any variable is the workspace of the outermost function in which it is defined and used. This means that a variable defined in the outer function could be used in an inner function (without passing it). A variable defined in the inner function *could* be used in the outer function, but if it is not used in the outer function the scope is just the inner function.

For example, the following function calculates and returns the volume of a cube. Three arguments are passed to it, the length and width of the base of the cube and also the height. The outer function calls a nested function that calculates and returns the area of the base of the cube.

```
nestedvolume.m
function outvol = nestedvolume(len, wid, ht)
% nestedvolume receives the length, width, and
% height of a cube and returns the volume; it calls
% a nested function that returns the area of the base
% Format: nestedvolume(length,width,height)

outvol = base * ht;

function outbase = base
% returns the area of the base
outbase = len * wid;
% end base function
end % nestedvolume function
```

> Note
> It is not necessary to pass the length and width to the inner function, since the scope of these variables includes the inner function.

An example of calling this function follows:

```
>> v = nestedvolume(3,5,7)
v =
105
```

Output arguments are different from variables. The scope of an output argument is just the nested function; it cannot be used in the outer function. In this example, *outbase* can only be used in the *base* function; its value, for example, could not be printed from *nestedvolume*. Examples of nested functions will be used in the section on graphical user interfaces.

## 10.5 RECURSIVE FUNCTIONS

Recursion occurs when something is defined in terms of itself. In programming, a *recursive function* is a function that calls itself. Recursion is used very commonly in programming, although many simple examples (including some shown in this section) are actually not very efficient and can be replaced by iterative methods (loops, or vectorized code in MATLAB). Nontrivial examples go beyond the scope of this book, so the concept of recursion is simply introduced here.

The first example will be of a factorial. Normally, the factorial of an integer n is defined iteratively:

```
n! = 1 * 2 * 3 * ... * n
```

For example, 4! = 1 * 2 * 3 * 4, or 24.

Another, recursive definition is

```
n! = n * (n - 1)!   general case
1! = 1             base case
```

This definition is recursive because a factorial is defined in terms of another factorial. There are two parts to any recursive definition: the general (or inductive) case and the base case. We say that in general the factorial of n is defined as n multiplied by the factorial of (n - 1), but the base case is that the factorial of 1 is just 1. The base case stops the recursion.

For example,

```
3! = 3 * 2!
2! = 2 * 1!
1! = 1
= 2
= 6
```

The way this works is that 3! is defined in terms of another factorial, as 3 * 2!. This expression cannot yet be evaluated, because first we have to find the value of 2!. So, in trying to evaluate the expression 3 * 2!, we are interrupted by the recursive definition. According to the definition, 2! is 2 * 1!.

Again, the expression 2 * 1! cannot yet be evaluated because first we have to find the value of 1!. According to the definition, 1! is 1. Since we now know what 1! is, we can continue with the expression that was just being evaluated; now we know that 2 * 1! is 2 * 1, or 2. Thus, we can now finish the previous expression that was being evaluated; we know that 3 * 2! is 3 * 2, or 6.

This is the way recursion always works. With recursion, the expressions are put on hold with the interruption of the general case of the recursive definition. This keeps happening until the base case of the recursive definition applies. This finally stops the recursion, and then the expressions that were put on hold are evaluated in the reverse order. In this case, first the evaluation of 2 * 1! was completed, and then 3 * 2!.

There must always be a base case to end the recursion, and the base case must be reached at some point. Otherwise, infinite recursion would occur (theoretically, although MATLAB will stop the recursion eventually).

We have already seen the built-in function factorial in MATLAB to calculate factorials, and we have seen how to implement the iterative definition using a running product. Now we will instead write a recursive function called fact. The function will receive an integer n, which we will for simplicity assume is a positive integer, and will calculate n! using the recursive definition given previously.

```
function facn = fact(n)
% fact recursively finds n!
% Format: fact(n)
if n == 1
    facn = 1;
else
    facn = n * fact(n - 1);
end
end
```

The function calculates one value, using an if-else statement to choose between the base and general cases. If the value passed to the function is 1, the function returns 1 since 1! is equal to 1. Otherwise, the general case applies. According to the definition, the factorial of n, which is what this function is calculating, is defined as n multiplied by the factorial of (n - 1). So, the function assigns n * fact(n - 1) to the output argument.

How does this work? Exactly the way the example was sketched above for 3!. Let's trace what would happen if the integer 3 is passed to the function:

```
fact(3) tries to assign 3 * fact(2)
    fact(2) tries to assign 2 * fact(1)
        fact(1) assigns 1
    fact(2) assigns 2
fact(3) assigns 6
```

When the function is first called, 3 is not equal to 1, so the statement

```
facn = n * fact(n - 1);
```

is executed. This will attempt to assign the value of 3 * fact(2) to facn, but this expression cannot be evaluated yet and therefore a value cannot be assigned yet because first the value of fact(2) must be found.

Thus, the assignment statement has been interrupted by a recursive call to the fact function. The call to function fact(2) results in an attempt to assign 2 * fact(1), but again this expression cannot yet be evaluated. Next, the call to the function fact(1) results in a complete execution of an assignment statement since it assigns just 1. Once the base case has been reached, the assignment statements that were interrupted can be evaluated, in the reverse order.

Calling the function yields the same result as the built-in factorial function, as follows:

```
>> fact(5)
ans =
120
```

```
>> factorial(5)
ans =
120
```

The recursive factorial function is a very common example of a recursive function. It is somewhat of a lame example, however, since recursion is not necessary to find a factorial. A for loop can be used just as well in programming (or, of course, the built-in function in MATLAB).

Another, better, example is of a recursive function that does not return anything, but simply prints. The following function prtwords receives a sentence, and prints the words in the sentence in reverse order. The algorithm for the prtwords function follows:

- Receive a sentence as an input argument.
- Use strtok to break the sentence into the first word and the rest of the sentence.
- If the rest of the sentence is not empty (i.e., if there is more to it), recursively call the prtwords function and pass to it the rest of the sentence.
- Print the word.

The function definition follows:

```
prtwords.m
function prtwords(sent)
% prtwords recursively prints the words in a string
% in reverse order
% Format: prtwords(string)
[word, rest] = strtok(sent);
if ~isempty(rest)
   prtwords(rest)
end
disp(word)
end
```

Here is an example of calling the function, passing the sentence “what does this do”:

```
>> prtwords('what does this do')
do
this
does
what
```
