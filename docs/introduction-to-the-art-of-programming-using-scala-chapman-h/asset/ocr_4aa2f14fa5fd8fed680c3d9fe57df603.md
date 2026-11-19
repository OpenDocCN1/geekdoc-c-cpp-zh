```
println("Enter a test grade.")
tests := readDouble()
case 2 >>
println("Enter a quiz grade.")
quizzes := readDouble()
case 3 >>
println("Enter an assignment grade.")
assignments := readDouble()
case 4 >>
println("The average is " +
courseAverage(tests,assignments,quizzes))
case 5 >>
case _ >>
println("Unknown option. Try again.")
} while(option!=5)
}
```

Whether you use this or the code in section 7.11 is primarily a question of style. Most developers would probably write this version by default, but that is mainly because most developers have a background in imperative programming and will tend to favor this approach for reasons of familiarity.

# 8.3 for Loop

The while loop is the simplest loop, but it is not the most commonly used loop in most languages. In languages that provide a for loop, it is typically the most commonly used loop. The for loop in Scala is a bit different from that provided in many other languages, but you will probably find that it is the one that you turn to the most when you are putting iteration into your code.

In most languages, the natural usage of the for loop is to count so we will start with that. A for loop that counts from 1 to 10 and prints out the values would be written as follows in Scala.

```
for(i <- 1 to 10) {
 println(i)
}
```

The name i is a variable name just like you would get with a val declaration for Scala. As such, you can call it whatever you want. For counting loops it is very common to use names such as i, j, and k. However, anything will work and as with other variable names, it is better if your choice communicates something to those reading the code to make it easier for them to understand. After the variable name is an arrow pointing to the left made from a less than and a hyphen or minus sign. You will see this in all of your for loops in Scala. You can read the <- as "in". After that is a nice expression that you should be able to read. We will talk more about exactly what that means shortly. You can read this for loop as something like "for i in 1 to 10".

As we saw in chapter 7, the indexes in collections in Scala do not start counting at one. Instead, they start counting at zero. As such, you often will not count from 1 to 10. Instead, we would normally count from 0 up to 9. This could be expressed in Scala by