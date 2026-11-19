```
```scala
scala> fact(10)
res2: Int = 3628800
```
```

```
```scala
scala> fact(15)
res3: Int = 2004310016
```
```

```
```scala
scala> fact(20)
res4: Int = -2102132736
```
```

The first two show you that the factorial function grows very quickly. Indeed, programs that do factorial work are referred to as intractable because you can not use them for even modest-size problems. The third example though shows something else interesting. The value of 20! should be quite large. It certainly should not be negative. What is going on here?

If you remember back to chapter 3, we talked about the way that numbers are represented on computers. Integers on computers are represented by a finite number of bits. As a result, they can only get so large. The built in number representations in Scala use 32 bits for Int. If we changed our function just a bit to use Long we could get 64 bits. Let's see that in action.

```
```scala
scala> def fact(n:Long):Long = if(n<2) 1L else n*fact(n-1)
fact: (n: Long)Long
```
```

```
```scala
scala> fact(20)
res5: Long = 2432902008176640000
```
```

```
```scala
scala> fact(30)
res6: Long = -8764578968847253504
```
```

The 64 bits in a Long are enough to store 20!, but they still fall short of 30!. If we give up the speed of using the number types hard wired into the computer, we can represent much larger numbers. We can then be limited by the amount of memory in the computer. That is a value not measured in bits, but in billions of bytes. To do this, we use the type BigInt.

The BigInt type provides us with arbitrary precision arithmetic. It does this at the cost of speed and memory. You do not want to use BigInt unless you really need it. However, it can be fun to play with using a function like factorial which has the possibility of getting quite large. Let us redefine our function using this type and see how it works.

```
```scala
scala> def fact(n:BigInt):BigInt = if(n<2) 1L else n*fact(n-1)
fact: (n: BigInt)BigInt
```
```

```
```scala
scala> fact(30)
res7: BigInt = 265252859812191058636308480000000
```
```

```
```scala
scala> fact(150)
res8: BigInt = 57133939545859045097892268165040031985575860112641
82548378337198212485933939316257448675311543771078787468542041626
662501986845044663559419921296626657494200000957577279023262557004449624
7240546790721148544372122697556200000000000000000000000000000000000000
00
```
```

Not only can this version take the factorial of 30, it can go to much larger values as you see here. There are not that many applications that need these types of numbers, but they can certainly be fun to play with.