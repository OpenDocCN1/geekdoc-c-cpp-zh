
For any if expression that does not fit on a single line, you should consider using a format like this.

```
if(condition) {
    ...
} else {
    ...
}
```

Being consistent with this format can help make your code more readable and prevent errors.

## Common Bug

One common error that novice programmers encounter with the if statement occurs when they put more than one expression after the if or the else without using curly braces. Here is an example of how that can happen. We start with the following code that calculates an area.

```
val area = if(shape=="circle")
    math.Pi*radius*radius
else
    length*width
```

Here the if is broken across multiple lines so there is not one long line of code. This can make it easier to read. There are no curly braces, but they are not needed because each part of the if has only a single expression.

Now consider the possibility that the program this is part of does not work. To help figure out what is going on, you put print statements in so that you know when it uses the circle case and when it uses the rectangle case. The error comes when the code is changed to something like this.

```
val area = if(shape=="circle")
    println("Circle")
    math.Pi*radius*radius
else
    println("Rectangle")
    length*width
```

Now both branches have two expressions and we have a problem. This code needs curly braces, but they are easy to forget because the indentation makes the code look fine. Scala does not care about indentation. That is only for the benefit of humans. In reality, this code should look something like the following.

```
val area = if(shape=="circle") {
    println("Circle")
    math.Pi*radius*radius
} else {
    println("Rectangle")
    length*width
}
```

What about the other parts of our admission park entrance cost? We also wanted to check if the person had a cooler or if they wanted to get into the water park. These should both be variables of type Boolean. We might call them cooler and waterPark. Let us say it costs an additional $5 to bring in a cooler and $10 to go to the water park. If we used the if as an expression we can type in the following:

```
val cost = (if(age<13) 20 else 35)+(if(cooler) 5 else 0)+
(if(waterPark) 10 else 0)
```

Here we are adding together the results of three different if expressions. This format is somewhat specific to functional languages. It would be more common in most languages to see it this way instead:

```
var cost = 20
if(age >= 13) cost = 35
if(cooler) cost = cost + 5
if(waterPark) cost = cost + 10
```

In this second form, we use if as a statement instead of an expression and have the body of the if change, or mutate, the value of the variable cost.

### Note on Style

While there are differences between the functional and imperative versions of code in different applications in regard to things like performance and the likelihood of errors, at this stage those should not be your top concerns. You should pick the style that makes the most sense to you. Later you can evaluate the differences and pick the approach that best fits the task.

In the second and third if statements, the name cost is repeated. This type of repetition is often avoided in programming. Many languages, including Scala, include operations that allow us to avoid it. When the duplication is caused like this with an assignment and a variable appearing on both sides of the equals sign, it is possible to use an abbreviated syntax where the operator is placed in front of the equals sign like this:

```
var cost = 20
if(age >= 13) cost = 35
if(cooler) cost += 5
if(waterPark) cost += 10
```

## 4.3 Comparisons

The first if statement shown in the previous section uses >= to do a comparison between two values. You likely had no problem figuring out that this can be read as greater than or equal to. Your keyboard does not have a ≥ key so instead we use two characters in a row. All of your normal comparisons that you are used to exist in Scala, but some, like the greater than or equal to, differ from how you are used to writing them on paper.

The simplest comparison you can do is to check if two things are the same or different. You read this as saying that two things are equal or not equal to one another. In Scala we represent these with == and != respectively. Note that the check for equality uses two equal signs. A single equal sign in Scala stands for assignment, which we have already seen stores a value into a variable. The double equal sign checks if two expressions have the same value and produces a Boolean value the result of the comparison. Here are a few examples of the use of this in the REPL.

```
scala> 2==3
res1: Boolean = false

scala> 7==7
res2: Boolean = true

scala> 'a'=='a'
res3: Boolean = true

scala> "hi"=="there"
res4: Boolean = false

scala> "mom".length=="dad".length
res5: Boolean = true
```

The != operator is basically the opposite of ==. It tells us if two things are different and should be read as not equal. As we will see, it is customary in Scala to read the exclamation point, pronounced "bang" in many computing contexts, as not. Any of the examples above could use ! instead of == and the result would have been the opposite of what is shown.

In addition to equality and inequality, there are also comparisons of magnitude like the age > 13 that we used above. The comparisons of magnitude in Scala are done with <, >, <=, and >=. These also give us back a value of the Boolean type so it will be either true or false. The order of the characters in <= and >= is significant. They are in the same order that you say them, "less than or equal to" and "greater than or equal to", so it will not be hard to remember. If you reverse the order, Scala will not be able to figure out what you mean and will return an error.

```
scala> 5=<9
<console>:6: error: value < is not a member of Int
       5=<9
       ^
```

You can use == or != on any of the different types in Scala, both those we have talked about and everything that we have not yet talked about. This is not the case for the magnitude comparisons. While you can use <, >, <=, and >= for many of the types that we have seen so far, not every type has an order where these comparisons makes sense. We will have types for things like colors, shapes, and fruits. Magnitude comparisons will not make sense with these and they will not work if you try to use them.

## Equality vs. Identity (Advanced)

If you have experience with Java, you might find the behavior of == confusing. This is because in Scala, == does what most people expect, it checks for equality between values. For anyone who has not programmed in Java he/she might wonder what other options there are. We will see later that objects with the same value are not necessarily the same objects. If you go to a store and pick up two boxes of the same type of item, they are basically equal as far as you can tell, but they are not the same object. Each one has its own identity.

There are times in programming when you don't want to just check if two things are equal, you want to actually know if they are the same thing. This requires doing a check for identity. In Scala we use eq to check if two things are the same thing. We can show an example of where eq and == return different result.

```
scala> "sssss" eq "s"*5
res8: Boolean = false

scala> "sssss" == "s"*5
res9: Boolean = true
```

## 4.4 Boolean Logic

Imagine if the theme park had a policy where seniors are charged the same amount as children. So now anyone over 65 or anyone under 13 should pay the reduced rate. We could accomplish this by having separate if statements in either the functional or the imperative manner.

```
val cost = if(age<13) 20 else if(age>65) 20 else 35
```

or

```
var cost = 20
if(age > 13) cost = 35
if(age > 65) cost = 20
```

Both of these are verbose, potentially inefficient, and prone to errors. The errors occur because in both we had to enter the number 20 in two places. What we would really like to say is exactly what we said in English. We want to say that we use the lower rate if the person is under 13 or over 65 and use the higher rate otherwise. Boolean logic gives us the ability to say this.

There are four different BOOLEAN OPERATORS we can use to build complex Boolean expressions from simple ones. These are shown in table 4.1. Table 4.2 shows the value that results from applying these different operators on different arguments.
