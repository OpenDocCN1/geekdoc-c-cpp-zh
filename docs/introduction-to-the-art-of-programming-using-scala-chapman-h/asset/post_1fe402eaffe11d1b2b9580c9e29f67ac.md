
- 12. Convert your code from project 6 to use functions.

- 13. Neglecting air resistance, objects that are thrown or fired into the air travel on a parabolic path of the form x(t) = vx*t, y(t) = -1/2 gt^2 + vy*t + h, where vx and vy are the components of the velocity, g is the acceleration due to gravity, and h is the initial height. Write a function that is passed the speed, the angle relative to the ground, and the initial height of a projectile and results in the distance the projectile will go before it hits the ground with y(t) = 0.

## Chapter 6

### Recursion for Iteration

- 6.1 Basics of Recursion ........................ 111
- 6.2 Writing Recursion ........................ 113
- 6.3 User Input ............................... 117
- 6.4 Abstraction .............................. 120
- 6.5 Matching ................................. 123
- 6.6 Putting it Together ...................... 125
- 6.7 Looking Ahead ............................ 127
- 6.8 End of Chapter Material .................. 128
  - 6.8.1 Problem-Solving Approach ............. 128
  - 6.8.2 Summary of Concepts .................. 128
  - 6.8.3 Self-Directed Study .................. 129
  - 6.8.4 Exercises ............................ 130
  - 6.8.5 Projects ............................. 131

Gaining conditionals provided us with a lot of power. We are now able to express logic in our code. Adding functions gave us the ability to break problems into pieces and repeat functionality without retyping code. There is still something very significant that we are missing. Now when we write a piece of logic, it happens once. We can put that logic into a function and then call the function over and over, but it will only happen as many times as we call it. We can not easily vary the number of times that something happens. There is more than one way to make something happen multiple times in Scala. One of these ways, recursion, we can do with just functions and conditionals, constructs that we have already learned.

### 6.1 Basics of Recursion

Recursion is a concept that comes from mathematics. A mathematical function is recursive if it is defined in terms of itself. To see how this works, we’ll begin with factorial. You might recall from math classes that n! is the product of all the integers from 1 up to n. We might write this as n! = 1 * 2 * ... * n. More formally we could write it like this.

```
n! = \prod_{i=1}^{n} i
```

Both of the formal and informal approaches define factorial in terms of just multiplication, and assume that we know how to make that multiplication happen repeatedly. We can be more explicit about the repetition if we write the definition using recursion like this.

```
n! = \begin{cases} 1 & n < 2 \\ n * (n - 1)! & \text{otherwise} \end{cases}
```

In this definition, the factorial function is defined in terms of itself. To describe what factorial is, we use factorial.

To see how this works, let us run through an example and take the factorial of 5. By our definition we get that 5! = 5 * 4!. This is because 5 is not less than 2. Subsequently, we can see that 4! = 4 * 3! so 5! = 5 * 4 * 3!. This leads to 5! = 5 * 4 * 3 * 2! and finally to 5! = 5 * 4 * 3 * 2 * 1.

This definition and its application illustrate two of the key aspects of recursion. There are two possibilities for the value of this function. Which one we use depends on the value of n. In the case where n is less than 2, the value of the factorial is 1. This is called a base case. All recursive functions need some kind of base case. The critical thing about a base case is that it is not recursive. When you get to a base case, it should have a value that can be calculated directly without reference back to the function. Without this you get what is called INFINITE RECURSION. There can be multiple different base cases as well. There is no restriction that there can be only one, but there must be at least one.

To see why the base case is required, consider what would happen without it. We would still get 5! = 5 * 4 * 3 * 2!, but what would happen after that? Without a base case, 2! = 2 * 1!. Technically there is not a problem there, but what about 1! = 1 * 0! in the absence of a base case and 0! = 0 * (-1)!. This process continues on forever. That is why it is called infinite recursion.

The second case of the recursive definition demonstrates the recursive case. Not only does this case refer back to the function itself, it does so with a different value and that value should be moving us toward a base case. In this case, we define n! In terms of (n - 1)!. If the recursive case were to use the same value of n we would have infinite recursion again. Similarly, if it used a value greater than n we would also have infinite recursion because our base case is for small numbers, not large numbers.

What else could we define recursively? We could define multiplication, which is used by factorial, recursively. After all, at least for the positive integers, multiplication is nothing more than repeated addition? As with the factorial, we could define a definition of multiplication between positive integers that uses a math symbol that assumes some type of repetition like this.

```
m * n = \sum_{i=1}^{n} m
```

This says that m * n is m added to itself n times. This can be written as a recursive function in the following way.

```
m * n = \begin{cases} 0 & n = 0 \\ m + m * (n - 1) & \text{otherwise} \end{cases}
```

This function has 2 cases again, with a base case for a small value and a second, recursive case, that is defined in terms of the value we are recursing using a smaller value of that argument.

We could do the same type of things to define exponentiation in terms of multiplication. We could also use an increment (adding 1) to define addition by higher numbers. It is worth taking a look at what that would look like.

```
m + n = \begin{cases} m & n = 0 \\ 1 + m + (n - 1) & \text{otherwise} \end{cases}
```

While this seems a bit absurd, it would be less so if we named our functions. Consider the following alternate way of writing this.

```
add(m, n) = { m n = 0 1 + add(m, n - 1) otherwise }
```

Now it is clear that as long as we can do increment (+1) and decrement (-1) we could write full addition. With full addition we could write multiplication. With multiplication we can write exponentiation or factorial. It turns out that this is not all you can do. It might be hard to believe, but if you have variables, recursion (which simply requires functions and an if construct), increment, and decrement, you have a full model of computation. It can calculate anything that you want. Of course, we do not do it that way because it would be extremely slow. Still, from a theoretical standpoint it is very interesting to know that so much can be done with so little.

### 6.2 Writing Recursion

We have seen the mathematical side of recursion and have written some basic mathematical functions as recursive functions. Now we need to see how we write these things and more in Scala. The translation from math functions to programming functions is not hard. In fact, little will change from the math notation to the Scala notation.

As before, we will begin with the factorial function. Here is the factorial function written in scala in the REPL.

```
scala> def fact(n:Int):Int = if(n<2) 1 else n*fact(n-1)
```

```
fact: (n: Int)Int
```

We have called the function fact, short for factorial. The body of the function is a single if expression. First it checks the value of n to see if it is less than 2. If it is, the expression has a value of 1. Otherwise it is n*fact(n-1). We can see the results of using this function here:

```
scala> fact(5)
```

```
res1: Int = 120
```

We see here that it correctly calculates the factorial of 5.

One significant difference between recursive and non-recursive functions in Scala is that we have to specify the return type of recursive functions. If you do not, Scala will quickly let you know it is needed.

```
scala> def fact(n:Int) = if(n<2) 1 else n*fact(n-1)
```

```
<console>:6: error: recursive method fact needs result type
```

```
def fact(n:Int) = if(n<2) 1 else n*fact(n-1)
```

Factorial is an interesting function that is significant in Computer Science when we talk about how much work certain programs have to do. Some programs have to do an amount of work that scales with the factorial of the number of things they are working on. We can use our factorial function to see what that would mean. Let us take the factorial of a few different values.
