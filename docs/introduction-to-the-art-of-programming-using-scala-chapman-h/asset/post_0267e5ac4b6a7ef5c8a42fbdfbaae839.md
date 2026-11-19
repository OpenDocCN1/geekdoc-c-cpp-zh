
```
}
mainGrades
}
```

This begins with the printMenu function which simply prints a menu. The only thing of interest here is the use of the triple quote string so that the string can be made to span multiple lines. If you do not do this, you will have to use \n to denote line breaks.

In this imperative version, the printMenu function is followed by the declaration of three variables. They are all vars and they are of the type List[Double]. They have to be vars because the List itself is immutable. So whenever something is added we have to change the variable reference and point to a new List. Remember, this can be done efficiently for the List type so that is fine.

If you type this code in and play with it a bit, you will probably find that you can make it behave poorly. In particular, you can get it so that when you ask for the average you get an output like this.

The average is NaN

This should lead you to two questions. First, what is this thing called NaN? Second, what is causing this? Technically the second matters more because we need to know that to fix it. However, knowing the answer to the first can help you figure it out if you were not able to do so from your testing. The Double type, as we have discussed previously, is used to represent numeric values that have fractional parts. It has a rather large range and good precision, but it is technically a fixed precision type. You can not represent any real number with it. In addition, some mathematical operations produce results that are not well defined. Consider the following.

```
scala> 1.0/0.0
res2: Double = Infinity
```

```
scala> -1.0/0.0
res3: Double = -Infinity
```

You should have learned in a math class that you can not divide by zero. If you do this with Ints you get an error. However, if you do it with Doubles you get what you see here. Any operation that goes outside the range of the Double will also get you either Infinity or -Infinity, depending on which side of the range it goes out on as is shown here.

```
scala> 1e150*1e200
res6: Double = Infinity
```

What does all of this have to do with NaN? Well, NaN stands for "Not-a-Number" and it is the result of an operation when it is not clear what the result should be. One way to get this is to add Infinity and -Infinity or do other operations with Infinity or -Infinity that the computer can not know the result of. Consider this example.

```
scala> 1e150*1e200-1.0/0.0
res10: Double = NaN
```

In general the computer can not know if this would be out of range on the positive or negative so it goes to NaN because it gives up. There is one other way to get a NaN: divide zero by zero.

```
scala> 0.0/0.0
res11: Double = NaN
```

This is what is happening to cause our error, and it happens when zero test or assignment grades or only one quiz grade have been entered.

If we have no test or assignment grade, the normal average will return 0.0/0.0, as the sum is the Double 0.0 and the length is the Int 0. If the list of quiz grades only has one element, then that one is the minimum. So the function returns (x-x)/(1-1) where x is the one grade as a Double. Clearly that is going to be a NaN. So how do we fix this? We need to make the average and the averageDropMin functions a bit smarter so that they have special cases in the instances when they should not do division. We can do this by putting if expressions in both.

```
def average(nums: Double*): Double =
  if(nums.isEmpty) 0 else nums.sum/nums.length
```

```
def averageDropMin(nums: Double*): Double =
  if(nums.isEmpty || nums.tail.isEmpty) 0 else
  (nums.sum-nums.min)/(nums.length-1)
```

If you use these versions of the functions things should work well.

Now to the functional alternative. The imperative version uses three var declarations outside of the function. These declarations can be seen by anything in the script that follows them. We typically refer to this as the GLOBAL SCOPE. For small scripts this might not be a problem, but you do not want to get into the habit of making things global. Anything that is global in a large program can be messed up by any line of code, making it very hard to track down certain types of errors. It is better to have our variables declared in a local SCOPE, inside of a function.

If we simply declare the variables inside of mainGrades, it will not work because when you make a recursive call, you get new versions of all of the local variables. Instead, we want to pass the three lists into the function as arguments. The arguments to a function act just like local val declarations except that the value is provided by the calling code. This new version will not include any var declarations, nor will it have any mutable values as everything is stored in immutable Lists. So other than the printing, it is completely functional. Here is what such a function might look like.

```
def mainGrades(tests: List[Double], assignments: List[Double],
               quizzes: List[Double]) {
  printMenu
  readInt() match {
    case 1 =>
      println("Enter a test grade.")
      mainGrades(readDouble() :: tests, assignments, quizzes)
    case 2 =>
      println("Enter a quiz grade.")
      mainGrades(tests, assignments, readDouble() :: quizzes)
    case 3 =>
      println("Enter an assignment grade.")
      mainGrades(tests, readDouble() :: assignments, quizzes)
    case 4 =>
      println("The average is *"+courseAverage(tests, assignments, quizzes))
      mainGrades(tests, assignments, quizzes)
    case 5 =>
    case 6 =>
      println("Unknown option. Try again.")
      mainGrades(tests, assignments, quizzes)
  }
}
```

Instead of mutating values, this version passes the newly built List into the recursive call where it is a completely new argument value for the next level down in the recursion. The options that do not change the Lists simply pass through the same values.

## 7.12 End of Chapter Material

### 7.12.1 Problem-Solving Approach

Despite the length of this chapter, no new valid statement types were introduced. Instead, a significant amount of flexibility was added in what you might do with the existing statement types. In particular, you can now use expressions with collection types and call methods on those collection types. You also learned that types themselves can be more complex with type parameters. You can make functions that take variable numbers of arguments and you can pass arguments into functions using pass-by-name.

### 7.12.2 Summary of Concepts

- Arrays and Lists are collections that allow us to store multiple values under a single name. They are sequences, meaning that the values have an order and each one is associated with an integer index. Indexes start at zero.

- Both can be created in a number of ways.

- Array(e1,e2,e3,...) or List(e1,e2,e3,...) to make short collections where you provide all the values.

- new Array[Type](num) will make an Array of the specified type with the specified number of elements. All elements will have a default value. This is the least common usage in Scala.

- Use the :: operator with Lists to append elements to the front and make a new List. Use Nil to represent an empty List.

- Array.fill(num)(byNameExpression) will make an Array of the specified size with values coming from repeated execution of the specified expression. This will also work for Lists.

- Array.tabulate(num)(functionOnInt) will make an Array with num elements with values that come from evaluating the function and passing it the index. Often function literals are used here. This will also work with List.

- Arrays have a fixed size and are mutable. Access and mutate using an index in parentheses: arr(i).

- Lists are completely immutable, but you can efficiently add to the front to make new Lists. Can be accessed with an index, but using head and tail is typically more efficient.

- The Scala collections, including Array and List, have lots of methods you can call on to do things.
