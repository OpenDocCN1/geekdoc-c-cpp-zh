```
for(i <- 0 until coeffs.length) {
  ret += coeffs(i)*math.pow(x,coeffs.length-1-i)
}
ret
}
```

This will work, but it is particularly inefficient. The use of math.pow for small integer exponents is very inefficient. Walking through the Array with the index is not bad, but if we decided to use a List for the coefficients that would change.

Recall that the for loop is intended to go through the elements of a collection. As such, we could just run through the elements of coeffs and perform the math. The only challenge in this is that we were using the index, i, to calculate the power of x as well. We could get rid of that and remove the use of pow if we simply went through the Array in the reverse order. Putting that logic into code produces this.

```
def evalPolyReverse(coeffs:Array[Double],x:Double):Double = {
  var ret=0.0
  var power=1.0
  for(c <- coeffs.reverse) {
    ret += c*power
    power*=x
  }
  ret
}
```

This version does not count with an index. Instead it runs through the array elements. Each value in the Array is put into c and then the return value is incremented. A separate variable called power is created with a value of 1.0 and each time through it is multiplied by x. This provides us with a running power of x and removes the need to call math.pow.

This function is also perfectly correct. It’s main drawback is that in order to do the powers of x properly, the Array had to be reversed. Given this usage, that will create a completely new Array and copy the elements across in the reverse order. While that is also inefficient, this does allow us to nicely illustrate the usage of the for loop to run through any collection, even one that is created through operations on other collections.

# 8.3.1 Range Type

Now that you have seen that the for loop really just runs through a collection, you might wonder about the counting usage with something like this.

```
for(i <- 0 until 10) { ... }
```

To understand this it might help to type some expressions into the REPL and see what is really going on. Here we have done that.

```
scala> 1 to 10
res8: scala.collection.immutable.Range.Inclusive with
scala.collection.immutable.Range.ByOne = Range(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)

scala> 0 until 10
res9: scala.collection.immutable.Range with
scala.collection.immutable.Range.ByOne = Range(0, 1, 2, 3, 4, 5, 6, 7, 8, 9)
```