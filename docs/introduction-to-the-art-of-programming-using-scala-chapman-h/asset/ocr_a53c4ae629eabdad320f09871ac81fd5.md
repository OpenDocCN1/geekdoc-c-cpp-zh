give us back 6. However, the two are not really doing the same thing. To make that clear, we will call them again and have the argument be a block that includes a print.

```
```scala
scala> incr(println("Eval"); 5)
Eval
About to increment.
res2: Int = 6
```
```

```
```scala
scala> incrByName(println("Eval"); 5)
About to increment.
Eval
res3: Int = 6
```
```

Now it is clear that they are not doing the same thing. When you pass an argument by value, it is evaluated before the function starts so that you can have the value to pass through. When you pass by name, the evaluation happens when the parameter is used. That is why the line "Eval" printed out after "About to increment." in the second case. The println in the function happens before the value of n is ever accessed.

Using pass-by-name gives you the ability to do some rather interesting things when mutations of values comes into play. To see that, we can write a slightly different function.

```
```scala
scala> def thriceMultiplied(n : => Int):Int = n*n*n
thriceMultiplied: (n: => Int)Int
```
```

It might seem that this method should be called cubed, but as we will see, this might not always apply for it because it uses pass-by-name. To start with, let us call it with an expression that gives a simple value, but prints something first.

```
```scala
scala> thriceMultiplied(println("Get value."); 5)
Get value.
Get value.
Get value.
res4: Int = 125
```
```

Note that the println statement happened three times. This is because the value n was used three times in the function. Had the parameter not been passed by-name, that would not have happened. It would have printed once, when the function was called. Try this for yourself.

This particular call still gave us a valid cube though. So why was the function not simply called cube? The reason is that if the code in the argument does the right thing, the result won't be a cube. Here is an example.

```
```scala
scala> var i=5
i: Int = 5
scala> thriceMultiplied({i+=1; i})
res5: Int = 336
```
```

336 is not a perfect cube. So how did we get this value? In this example we introduced a var. The code in the pass-by-name argument alters this var. As a result, every time that n is used, the value given by n is different. The first time we use n the value is 6 because the original 5 was incremented and then returned. The next time it is 7 because the 6 that it was set to the previous time is incremented again. The last time it is 8. So the answer is 6 * 7 * 8 = 336.

These calls with both parentheses and curly braces might seem odd. The creators of Scala