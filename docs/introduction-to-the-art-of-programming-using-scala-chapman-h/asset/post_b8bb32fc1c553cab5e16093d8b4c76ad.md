
```
scala> lst.map(_*2)
res0: List[Int] = List(14, 8, 12, 6, 18, 2)
```

- partition(p: (A)=>Boolean) - Takes a function that will operate on an element and return a Boolean. Returns a tuple with two new collections. The first contains only the elements for which the function is true and the second is the rest.

```
scala> lst.partition(_<5)
res0: (List[Int], List[Int]) = (List(4, 3, 1),List(7, 6, 9))
```

- takeWhile(p: (A)=>Boolean) - Takes a function that will operate on an element and return a Boolean. Returns a new collection that contains all elements all the elements at the beginning for which that function is true.

```
scala> lst.takeWhile(_>3)
res0: List[Int] = List(7, 4, 6)
```

While the first set of methods was straightforward, this group could use a bit more explanation. We will focus on map and filter because they are very standard in the functional programming world. Imagine we have a list or an array of people's names. This list might be very long, but for our sample code we will use just a few so you can see the illustration. The names are in the normal format that people write them: "first middle last" with the middle name being optional or potentially having multiple middle names. For programming purposes we would like them to be in the format "last, first middle" because we often care more about the last name. What we have described here is the application of a function to every element of a sequence to get back a new sequence with the modified elements. That is exactly what the map method does for us. All we have to do is figure out how we would write a function to do that transformation and then we can use it with map. The transformation we want to do is to take the last word in the name and move it to the front with a comma and a space between it and the first name. Basically, we want to split up the string on the last space. The methods listed above could do this nicely, if only they worked on a String. As it turns out, they do. We can use a String as a sequence of characters. So we can use lastIndexOf to find the last space and splitAt to make two Strings. We can see this on a particular string here.

```
scala> val name="Mark C. Lewis"
name: java.lang.String = Mark C. Lewis
scala> name.splitAt(name.lastIndexOf(' ')+1)
res45: (String, String) = (Mark C. ,Lewis)
```

Now all we need to do is put that back together in the opposite order with a comma and a space.

If we were going to be reorganizing names like this frequently, we could put this code in a stand-alone function. If not, we can use a function literal to define it on the fly. For this example, we will use the latter approach.

```
scala> val names=List("Mark C. Lewis","Jason C. Hughes",
"Glen R. Stewart","Jen Hogan")
names: List[java.lang.String] = List(Mark C. Lewis, Jason C. Hughes,
Glen R. Stewart, Jen Hogan)
```

```
scala> val lnames=names.map(n => {
|   val (rest,last)=n.splitAt(n.lastIndexOf(' ')+1)
|   last+", "+rest
| })
lnames: List[java.lang.String] = List(Lewis, Mark C. , Hughes, Jason C. , Stewart, Glen R. , Hogan, Jen )
```

So the use of map allowed us to complete a task in a quick and short way that could have taken us a fairly large amount of code using other approaches.

If you had a long list of these names, you might want to do something like find all the people who have last names beginning with a particular letter. For example, we might want to find everyone whose last names starts with an 'H'. For this we would use the filter function. The filter function will select out values that satisfy some condition and give us a sequence with only those values.

```
scala> lnames.filter(_.startsWith("H"))
res48: List[java.lang.String] = List(Hughes, Jason C. , Hogan, Jen )
```

Thanks to filter and the startsWith method, this is a very simple one-liner.

There are some other methods that were not listed above because they take a bit more explanation. They should not be too hard to understand if you have followed up to this point because they do exactly what we did ourselves earlier in this chapter with the operateNArray and operateNList functions. We will start with the reduce methods, reduceLeft and reduceRight. These methods take a function that operates on two elements of the sequence and returns a value of that type. The reduce methods repeatedly apply the function to successive elements the same way the operateNArray and operateNList methods did. The difference between the two is whether they apply the operations moving from left to right or from right to left. If the operation is commutative, like addition or multiplication, then the order does not impact the result, only potentially the efficiency. For non-commutative operations it can matter. Here are a few examples using the lst variable that we defined earlier.

```
scala> lst.reduceLeft(_+_)
res49: Int = 30
scala> lst.reduceLeft(_*_)
res50: Int = 45360
scala> lst.reduceLeft(_-_)
res51: Int = -16
scala> lst.reduceRight(_-_)
res52: Int = 14
```

The first two calls do what we have seen before taking the sum and product of the list. The last two use a difference, which is not commutative, and show how the results of reduceLeft and reduceRight are different. The reduceLeft method gives us (((((7-4)-6)-3)-(9-1))-1. The reduceRight method gives us 7 - (4 - (6 - (3 - (9 - 1)))).

In the last chapter we made a recursive method that could do these types of operations with user input. That differed from what we did in this chapter in that we had to pass in an extra value to use when the user terminated the recursion. We did not do anything special with that, but it could have opened other possibilities. The reduce operations have to operate on the element type of the collection for both arguments because that is what happens in the most deeply nested application. If we specify the base value, the function can take one argument of a different type than the elements in the sequence as long as it returns that type as well. If we say that the sequence has type A and we want a function that will produce function B then the function has the form (B, A) => B and we provide a first value of type B. We can run through the sequence applying this function to each of the A values until we get a final B at the end.

This functionality is provided by the foldLeft and foldRight methods. These methods use something we have not seen yet, currying. A curried function is a function that takes one set of arguments and returns a function that takes another set of arguments.3 Here is a simple example of making a curried function using the normal Scala function type and function literal syntax:

```
scala> def add(x:Int):(Int)=>Int = (y:Int)=>x+y
add: (x: Int) => (Int => Int)

scala> val plus5=add(5)
plus5: (Int) => Int = <function1>

scala> plus5(6)
res54: Int = 11
```

The first input defines a function named add that takes an integer and returns a function which takes an integer and returns an integer. The add function is a higher-order function because it returns a function. In the second line we call add and pass it the argument 5. We store the result of this in a variable named plus5. Note that plus5 is actually a function that takes an integer and returns an integer. At the end we call plus5 and pass it the value 6, which gives us back 11.

This example shows what it means to curry a function. There can be times when this approach is quite useful. For that reason, Scala, and a number of other languages, provide a shortcut for doing it. If you define a function and follow it with more than one argument list, the function is curried. So the above could be entered like this instead.

```
scala> def add(x:Int)(y:Int) = x+y
add: (x: Int)(y: Int)Int

scala> val plus5=add(5)_
plus5: (Int) => Int = <function1>

scala> plus5(6)
res55: Int = 11
```

One big difference here is the underscore where the second argument list would go. This tells Scala that you really meant to only specify the first argument.

The topic of currying is introduced here because the foldLeft and foldRight methods are curried. The first argument list takes the base value to use on the first application. The second list is the function to apply. The types A and B do not have to be different so we can use foldLeft to sum up a list of integers like this.

```
scala> lst.foldLeft(0)(_+_)
res57: Int = 30
```

3 The term currying comes from the name of Haskell Curry, a mathematician and logician.
