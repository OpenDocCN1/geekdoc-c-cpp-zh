
```scala
scala> fact(10)
res2: Int = 3628800
```

```scala
scala> fact(15)
res3: Int = 2004310016
```

```scala
scala> fact(20)
res4: Int = -2102132736
```

The first two show you that the factorial function grows very quickly. Indeed, programs that do factorial work are referred to as intractable because you can not use them for even modest-size problems. The third example though shows something else interesting. The value of 20! should be quite large. It certainly should not be negative. What is going on here?

If you remember back to chapter 3, we talked about the way that numbers are represented on computers. Integers on computers are represented by a finite number of bits. As a result, they can only get so large. The built in number representations in Scala use 32 bits for Int. If we changed our function just a bit to use Long we could get 64 bits. Let's see that in action.

```scala
scala> def fact(n:Long):Long = if(n<2) 1L else n*fact(n-1)
fact: (n: Long)Long
```

```scala
scala> fact(20)
res5: Long = 2432902008176640000
```

```scala
scala> fact(30)
res6: Long = -8764578968847253504
```

The 64 bits in a Long are enough to store 20!, but they still fall short of 30!. If we give up the speed of using the number types hard wired into the computer, we can represent much larger numbers. We can then be limited by the amount of memory in the computer. That is a value not measured in bits, but in billions of bytes. To do this, we use the type BigInt.

The BigInt type provides us with arbitrary precision arithmetic. It does this at the cost of speed and memory. You do not want to use BigInt unless you really need it. However, it can be fun to play with using a function like factorial which has the possibility of getting quite large. Let us redefine our function using this type and see how it works.

```scala
scala> def fact(n:BigInt):BigInt = if(n<2) 1L else n*fact(n-1)
fact: (n: BigInt)BigInt
```

```scala
scala> fact(30)
res7: BigInt = 265252859812191058636308480000000
```

```scala
scala> fact(150)
res8: BigInt = 57133939545859045097892268165040031985575860112641
82548378337198212485933939316257448675311543771078787468542041626
662501986845044663559419921296626657494200000957577279023262557004449624
7240546790721148544372122697556200000000000000000000000000000000000000
00
```

Not only can this version take the factorial of 30, it can go to much larger values as you see here. There are not that many applications that need these types of numbers, but they can certainly be fun to play with.

Now that we have beaten factorial to death, it is probably time to move on to a different example. The last section was all about examples pulled from mathematics. The title of this chapter though is using recursion for iteration. This is a far broader programming concept than the mathematical functions we have talked about. So let us use an example that is very specific to programming.

A simple example to start with is to write a function that will “count” down from a certain number to zero. By count here we will print out the values. Like the factorial we will pass in a single number, the number we want to count down from. We also have to have a base case, the point where we stop counting. Since we are counting down to zero, if the value is ever below zero then we are done and should not print anything.

In the recursive case we will have a value, n, that is greater than or equal to zero. We definitely want to print n. The question is, what do we do after that? Well, if we are counting down, then we want to have the count down that begins with n-1. Indeed, this is how you should imagine the recursion working. Counting down from n is done by counting the n, then counting down from n-1. Converting this into code looks like the following:

```scala
def countDown(n:Int) {
  if(n>0) {
    println(n)
    countDown(n-1)
  }
}
```

The way this code is written, the base case does nothing so we have an if statement that will cause the function to simply return if the value of n is less than 0. You can call this function passing in different values for n to verify that it works.

Now let us try something slightly different. What if I want to count from one value up to another? In some ways, this function looks very much like what we already wrote. There are some differences though. In the last function we were always counting down to zero so the only information we needed to know was what we were counting from. In this case though, we need to be told both what we are counting from and what we are counting to. That means that our function needs two parameters passed in. A first cut at this might look like the following:

```scala
def countFromTo(from:Int,to:Int) {
  println(from)
  if(from==to) {
    countFromTo(from+1,to)
  }
}
```

This function will work fine under the assumption that we are counting up. However, if you call this with the intention of counting down so that from is bigger than to, you have a problem. To see why, let us trace through this function. First, let us see what happens if we call it with 2 and 5, so we are trying to count up from 2 to 5. What we are doing is referred to as tracing the code. It is the act of running through code to see what it does. This is an essential ability for any programmer. After all, how can you write code to complete a given task if you are not able to understand what the code you write do? There are lots of different approaches to tracing. Many involve tables where you write down the values of different variables. For recursive functions you can often just write down each call and what it does, then show the calls it makes. That is what we will do here. We will leave out the method name and just put the values of the arguments as that is what changes.

```
(2,5) => prints 2
↓
(3,5) => prints 3
↓
(4,5) => prints 4
↓
(5,5) => prints 5
```

The last call does not call itself because the condition `from==to` is false.

Now consider what happens if we called this function with the arguments reversed. It seems reasonable to ask the function to count from 5 to 2. It just has to count down. To see what it will do though we can trace it.

```
(5,2) => prints 5
↓
(6,2) => prints 6
↓
(7,2) => prints 7
↓
(8,2) => prints 8
↓
...
```

This function will count for a very long time. It is not technically infinite recursion because the Int type only has a finite number of values. Once it counts above 2^31 - 1 it wraps back around to -2^31 and counts up from there to 2 where it will stop. You have to be patient to see this behavior though. Even if it is not infinite, this is not the behavior we want. We would rather the function count down from 5 to 2. The question is, how can we do this? To answer this we should go back to the trace and figure out what it was doing in the first place.

Looking at the code and the trace you should quickly see that the problem is due to the fact that the recursive call is passed a value of `from+1`. So the next call is always using a value one larger than the previous one. What we need is to use +1 when we are counting up and -1 when we are counting down. This behavior can be easily added by replacing the 1 with an if expression. Our modified function looks like this.

```scala
def countFromTo(from:Int,to:Int) {
  println(from)
  if(from==to) {
    countFromTo(from+(if(from<to) 1 else -1),to)
  }
}
```

Now when the from value is less than the to value we add 1. Otherwise we will add -1. Since we do not get to that point if the two are equal, we do not have to worry about that situation. You should enter this function in and test it to make sure that it does what we want.

## 6.3 User Input

We are still limited in what we can realistically do because we are stuck using values that we can easily calculate. For example, we can go from one number to the one before it or the one after. We could use those values as inputs to more complex functions, but we still need them to be calculated from numbers we can nicely iterate through. These are shortcuts that will be fixed in the next chapter. For now, we can look at how to make the user (or more generally standard input) into a source of more interesting values.

We saw back in chapter 3 that we can call the function readInt to read an integer from standard input. Now we want to read multiple values and do something with them. We will start by taking the sum of a specific number of values. We can write a function called sumInputInts. We will pass this function an integer that represents how many integers we want the user to input and it will return the sum of those values. How can we define such a function recursively? Well, if we want to sum up 10 numbers, we could say that sum is the first number, plus the sum of 9 others. The base case here is that if the number of numbers we are supposed to sum gets below 1, then the sum is zero. Let us see what this would look like in code.

```scala
def sumInputInts(num:Int):Int = {
  if(num>0) {
    readInt()+sumInputInts(num-1)
  } else {
    0
  }
}
```

The if is being used as an expression here. It is the only expression in the function so it is the last one, and it will be the return value of the function. If num, the argument to the function, is not greater than zero, then the function returns zero. If it is, the function will read in a new value and return the sum of that value and what we get from summing one fewer values.

What if we don't know in advance how many values we are going to sum? What if we want to keep going until the end is reached? We could do this. One problem is determining what represents the end. We need to have the user type in something distinctly different that tells us they have entered all the values they want to sum. An easy way to do this would be to only allow the user to sum positive values and stop as soon as a non-positive value is entered. This gives us a function that does not take any arguments. We do not have to tell it anything. It will return to us an integer for the sum of the numbers entered before the non-positive value. Such a function could be written as follows.

```scala
def sumInputPositive():Int = {
  val n=readInt()
  if(n>0) {
    n+sumInputPositive()
  } else {
    0
  }
}
```

This time we read a new value before we determine if we will continue or stop. The decision is based on that value, which we store in a variable, n. Empty parentheses have been added
