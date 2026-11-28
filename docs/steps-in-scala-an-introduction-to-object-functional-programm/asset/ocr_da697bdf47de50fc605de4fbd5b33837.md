thus, its type is (R,S)=>T. Now let us see how we could rewrite the definition of object D:

```
object D extends ((Double, Double) =>Double) {
 def apply(x: Double,y: Double) = Math.sqrt(x*x+y*y)
 }
```

Using this notation one can easily specify the type of parameters of higher-order functions. For instance we define a higher-order function and use it:

```
scala> def f(g: Int=>Int,n: Int)=2*g(n)
f: ((Int) => Int,Int)Int
```

```
scala> val x = (a:Int)=> a+5
x: (Int) => Int = <function>
```

```
scala> var y = f(x,7)
y: Int = 24
```

A list, set or a hash table is an instance of some predefined class and as such it should be created using new command. Nevertheless, when creating lists, sets or hash tables we do not use this command. Thus, either this is an exception to the general rule, which is most unlikely or somehow the use of the command is made implicit, which seems to be the case. Indeed, for each such class definition, there is a companion object in which there are one or more definitions of method apply. These method definitions invoke the class constructor passing their arguments to the actual constructor. For example, here is how we could solve the problem of Exercise 2.2 on page 25:

```
class date (day:Int, month:Int, year:Int){
 def output () = println(day+"/"+month+"/"+year)
 }
```

```
object date {
 def apply(d:Int, m: Int, y: Int) = new date(d,m,y)
 def apply(d: Int, m: Int) = new date(d,m,2009)
 }
```

Now that we have defined this class and its companion object, we can create instances of this class and use them as shown below:

```
scala> var today = date(24,9,2008)
today: date = date@e77781
```