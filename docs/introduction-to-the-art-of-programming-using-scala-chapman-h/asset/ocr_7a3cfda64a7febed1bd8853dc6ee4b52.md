arguments to a version of the function that will do both. For this, the changing of the name is not important. What is important is that we will change the operation we were doing and the base value that was returned. The base value is easy to deal with. We simply pass in an argument to the method that is the value returned at the base. That might look like this.

```
def inputAndCount(base:Int):(Int,Int) = {
  val n=readLine()
  if(n!="quit") {
    val (s,c)=inputAndCount(base)
    (s.toInt,c+1)
  } else {
    (base,0)
  }
}
```

The argument base is passed down through the recursion and is also returned in the base case. However, this version is stuck with multiplication so we have not gained all that much.

Dealing with the multiplication is a bit harder. For that we need to think about what multiplication and addition really are and in particular how they are used here. Both multiplication and addition are operators. They take in two operands and give us back a value. When described that way, we can see they are like functions. Indeed, what we need is a function that takes two Ints and returns an Int. That function could be multiplication or addition and then the inputAndCount function would be flexible enough to handle either a sum or a product. It might look like this.

```
def inputAndCount(base:Int,func:(Int,Int)=>Int):(Int,Int) = {
  val n=readLine()
  if(n!="quit") {
    val (s,c)=inputAndCount(base,func)
    (func(s.toInt,c+1)
  } else {
    (base,0)
  }
}
```

The second argument to inputAndCount, which is called func, has a more complex type. It is a function type. It is a function that takes two Ints as arguments and returns an Int. As with base, we pass func through on the recursive call. We also used func in place of the * or the + in the first element of the return tuple in the recursive case. Now instead of doing s+n.toInt or s+n.toInt, we are doing func(s,n.toInt). What that does depends on the function that is passed in.

To make sure we understand this process we need to see it in action. Let us start with doing a sum and use the longest,easiest-to-understand syntax. We define a function that does addition and pass that in. For the input we type in the numbers 3, 4, and 5 followed by “quit”. Those values are not shown by the REPL.

```
scala> def add(x:Int,y:Int):Int = x+y
add: (x: Int, y: Int)Int
scala> inputAndCount(0,add)
res3: (Int, Int) = (12,3)
```

In the call to inputAndCount we used the function add, which was defined above it as the second argument. Using a function defined in this way forces us to do a lot of typing. This