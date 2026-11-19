
This function also shows another element that is common to most while loops and which can lead to a common form of bugs. The line i += 1 is what we often call the iterator of the loop. It is what moves us from one case to the next in the loop. The common bug is to accidentally leave out the iterator. Consider what happens in this code if you do that. Without the line i += 1, the value of i will never change. As a result, the condition will never change either and if it is true to begin with, it will be true forever. This leads to what we call an infinite loop, a loop that never exits. This type of error is easy to put into the code with a while loop, because the loop does not include anything in its structure to remind you to include the iterator.

## 8.2 do-while Loop

Scala provides a second construct that is very closely related to the while loop. It is the do-while loop. The syntax for the do-while loop is as follows.

```
do {
  statements
} while(condition)
```

The curly braces are not technically required here either, but it is rare to see a do-while loop without them. Again, the statement does very much what it says that it does. It will do the statements while the condition is true.

Given how very similar this sounds to the normal while loop, you might wonder what the difference is. The difference is implied by the layout. The normal while loop checks the condition before it executes the statements in the body of the loop. The do-while loop checks the condition after it executes the body of the loop. As a result, the body of a do-while loop will always execute at least once.

The do-while loop is not used that often in programming. The only times it is used are in situations where the POST-CHECK nature of the loop is helpful and you want the contents of the loop to always happen once. A common example of this is in menu based applications where you need to read what the user wants to do and then act on it. The decision of whether or not the loop should be executed again is based on what option the user picks.

The mainGrades function from the end of the last chapter was an example of this. In that chapter we wrote the program using recursion because that was the only method we knew for making the program execute the same code repeatedly. This function can be converted over to use a do-while loop and the result might look like the following.

```
def mainGrades {
  var tests=List[Double]()
  var assignments=List[Double]()
  var quizzes=List[Double]()
  var option=0

  do {
    printMenu
    option=readInt()
    option match {
      case 1 =>
      println("Enter a test grade.")
      tests := readDouble()
      case 2 =>
      println("Enter a quiz grade.")
      quizzes := readDouble()
      case 3 =>
      println("Enter an assignment grade.")
      assignments := readDouble()
      case 4 =>
      println("The average is " +
      courseAverage(tests,assignments,quizzes))
      case 5 =>
      case _ =>
      println("Unknown option. Try again.")
    } while(option!=5)
  }
}
```

Whether you use this or the code in section 7.11 is primarily a question of style. Most developers would probably write this version by default, but that is mainly because most developers have a background in imperative programming and will tend to favor this approach for reasons of familiarity.

## 8.3 for Loop

The while loop is the simplest loop, but it is not the most commonly used loop in most languages. In languages that provide a for loop, it is typically the most commonly used loop. The for loop in Scala is a bit different from that provided in many other languages, but you will probably find that it is the one that you turn to the most when you are putting iteration into your code.

In most languages, the natural usage of the for loop is to count so we will start with that. A for loop that counts from 1 to 10 and prints out the values would be written as follows in Scala.

```
for(i <- 1 to 10) {
 println(i)
}
```

The name i is a variable name just like you would get with a val declaration for Scala. As such, you can call it whatever you want. For counting loops it is very common to use names such as i, j, and k. However, anything will work and as with other variable names, it is better if your choice communicates something to those reading the code to make it easier for them to understand. After the variable name is an arrow pointing to the left made from a less than and a hyphen or minus sign. You will see this in all of your for loops in Scala. You can read the <- as "in". After that is a nice expression that you should be able to read. We will talk more about exactly what that means shortly. You can read this for loop as something like "for i in 1 to 10".

As we saw in chapter 7, the indexes in collections in Scala do not start counting at one. Instead, they start counting at zero. As such, you often will not count from 1 to 10. Instead, we would normally count from 0 up to 9. This could be expressed in Scala by replacing 1 to 10 with 0 to 9. However, it is very common that you want to start at zero and express the number of elements you want to go through. For this reason, the following also works in Scala.

```
for(i <- 0 until 10) {
  println(i)
}
```

Using until causes the counting to finish one before the last value listed.

The for loop in Scala is not just about counting though. Indeed, this usage is something of a special case in Scala. In general, the expression to the right of the <- in a for loop in Scala can evaluate to any type of collection. In other languages, this type of loop that runs through the elements of a collection is often called a FOR-EACH loop because it does something for each element of the collection. That might remind you of the foreach method from section 7.4. This is more than a passing resemblance, but that is something you do not need to understand at this point.

To illustrate this usage of the for loop, consider the following code in the REPL.

```
scala> List.tabulate(10)(i => i*i)
res0: List[Int] = List(0, 1, 4, 9, 16, 25, 36, 49, 64, 81)
```

```
scala> for(elem <- res0) {
     |   println(elem)
     | }
```

```
0
1
4
9
16
25
36
49
64
81
```

In this case, the for loop actually does exactly the same thing that foreach does and runs the code inside the loop on each of the different elements in the list. What code you put in the for loop can be arbitrarily complex. The println statements shown here just make simple examples.

A more general description of the syntax of the for loop would be the following.

```
for(name <- collection) statement
```

The name can be any valid Scala name. The collection can be any expression that results in a collection. The statement can be anything that you want to have happen. Frequently a code block is used and you will see multiple statements in curly braces.

Let us use a for loop to evaluate a polynomial. We will treat an Array[Double] as the polynomial where each element in the array is a coefficient of a term in the polynomial. For example, the polynomial 3x^2 + 6x^2 - 4x + 7 is represented as Array(3.0,6.0,-4.0,7.0). We want the function to evaluate the polynomial for a particular value of x that will also be passed into the function. We will write this in several ways. The first one will use a counting loop.

```
def evalPolyCount(coefs:Array[Double],x:Double):Double = {
var ret=0.0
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

### 8.3.1 Range Type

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
