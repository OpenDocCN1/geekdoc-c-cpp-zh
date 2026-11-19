
```
scala> math.sqrt(1e100)
scala> math.cos(math.Pi)
scala> 3000000000
scala> 3000000000L
scala> 3000000000.0
scala> 3e9
scala> 1/0
scala> 1.0/0.0
scala> 0.0/0.0
```

### 3.10.4 Exercises

- 1. What are the types of the following expressions?
  - (a) 1
  - (b) 1.7
  - (c) 1.0
  - (d) 'h'
  - (e) "hi"
  - (f) 5/8
  - (g) 1+0.5
  - (h) 7*0.5
  - (i) "hi".length

- 2. Do the following 8-bit binary arithmetic by hand.
  - (a) 10101101<sub>2</sub> + 11010100<sub>2</sub>
  - (b) 00111110<sub>2</sub> + 00111011<sub>2</sub>
  - (c) 01001010<sub>2</sub> + 00110010<sub>2</sub>

- 3. Convert the following decimal values to binary (8-bit), hex (2-digit), and octal (3-digit) by hand.
  - (a) 7
  - (b) 18
  - (c) 57
  - (d) 93
  - (e) 196

- 4. Convert the following hex values to binary and decimal by hand.
  - (a) 0x35
  - (b) 0x96
  - (c) 0xA8
  - (d) 0x7F

- 5. Convert the following decimal values to binary (8-bit) and hex (2-digit) by hand.
  - (a) -87
  - (b) -32
  - (c) -105
  - (d) -1

- 6. Write a script that will calculate how far a projectile will go given a launch speed and an angle ignoring friction. Assume that the projectile is launched from ground level with a certain speed in m/s and at a certain angle in radians. Use the fact that acceleration due to gravity is 9.8m/s^2. The steps in doing this would be to calculate the speed parallel and perpendicular to the ground with math.sin and math.cos, then figure out how long it takes for the projectile to slow to a vertical speed of zero (v = v0 - at), and use double that time as how long it stays in the air.

- 7. Using Scala as a calculator, figure out how much you have to make each year to bring home $100,000 assuming a 27% tax rate.

- 8. In the REPL, declare a variable with the type String that has the name str. Give it whatever string you want. On the next line, type str. then hit Tab to see the methods for String. By playing around with the REPL, try to figure out what the following methods do.
  - toUpperCase
  - trim
  - substring – This method takes two Int arguments.
  - replace – This method can be called with two Char arguments or two String arguments.

- 9. Kepler's third law of planetary motion says that P^2 \propto a^3, where P is the orbital period and a is the semi-major axis of the orbit. For our Sun, if you measure P in years and a in Astronomical Units (AU), the proportionality becomes equality. Look up the semi-major axis values for three bodies in our solar system other than the Earth and use Scala as a calculator to find the period according to Kepler's third law.

- 10. In this option you will write a little script that does part of a 1040-EZ. We have not covered enough for you to do the whole thing, but you can write enough to ask questions and do most of the calculations for lines 1-13. Do what you can and remember this is a learning exercise.

- 11. Your goal for this exercise is to write a script to calculate the cost of a simple, 3-ingredient, recipe. You start by asking the user for the names and amounts of the three ingredients. Then prompt them for the cost, per unit, of each ingredient. Output the total cost of each ingredient and for the whole recipe. To make things simple, feel free to use the Double type.

## Chapter 4

### Conditionals

- 4.1 Motivating Example ........................................ 71
- 4.2 The `if` Expression ........................................ 72
- 4.3 Comparisons ................................................ 75
- 4.4 Boolean Logic .............................................. 76
- 4.5 Bigger Expressions ......................................... 79
  - Bit-wise Arithmetic ........................................ 81
- 4.6 End of Chapter Material .................................... 83
  - 4.6.1 Problem-Solving Approach ............................ 83
  - 4.6.2 Summary of Concepts ................................. 84
  - 4.6.3 Self-Directed Study ................................. 84
  - 4.6.4 Exercises ............................................. 85
  - 4.6.5 Projects .............................................. 87

We solved some basic problems in the last chapter, but the techniques that we have access to are fundamentally limited at this point. The real problem is that all the lines in a script execute in the same order from top to bottom every time the script is run. In most real problems we need to be able to do what is called conditional execution, where something happens only in certain situations. In this chapter we will learn the most fundamental method for doing conditional execution in Scala and see how we can use it to solve more complex problems.

In order to do this properly, we need to develop a formalized way to express logic and put it into our programs. This system, called Boolean logic, will allow us to state the conditions under which various parts of our program will or will not happen.

### 4.1 Motivating Example

You have been asked to write a program that will calculate charges for people visiting a local amusement park. There are different charges for adult vs. child, whether they are bringing in a cooler, and whether they want to also get into the water park. We need to write code that will tell us how much the person pays. We will have the user input the needed information such as an `Int` for the persons age, a `Boolean` for whether they have a cooler, and another Boolean for whether they want to get into the water park.

This is something that we could not do last chapter because we did not have a way of performing logic. We could not say that we wanted to do something only in a particular situation. This ability to do different things in different situations is called conditional execution and it is a very important concept in programming. It is also critical for problem solving in general. Conditional execution gives you the ability to express logic and to solve much more complex problems than you could do without it.

### 4.2 The if Expression

Virtually all programming languages have a construct in them called if. The idea of this construct is you have a condition where one thing should happen if the condition is true. If the condition is false, then either nothing or something different will happen. In non-functional languages, the if construct is a statement. It has no value and simply determines what code will be executed. In Scala and other functional languages, the if is an expression which gives back a value. Scala allows you to use it in either style.

Let us start with an example, then we can broaden it to the more general syntax. Take the ticket price example and consider just the person's age. Say that we want to consider whether a person should pay the $20 children's rate or the $35 adult rate. For our purposes, a child is anyone under the age of 13. We could make a variable with the correct value with the following declaration using an if expression.

```
val cost = if(age<13) 20 else 35
```

This assumes that age is an Int variable that has been defined prior to this point. The first part of this line is a basic variable declaration as discussed in chapter 3. The new part of this is the use of if expression which checks the age and gives back one of two values depending on where age<13 is true or false.

This example uses the if as an expression. So we care about the value it gives us. In this type of usage, we always need to include an else because there has to be a value that is used if the expression, is false. This same type of behavior can be also accomplished with a var using the if as a statement.

```
var cost=20
if(age>=13) cost=35
```

This code creates a var and gives it the initial value of 20. It then checks if the age is greater than or equal to 13 and if so, it changes the value to 35. Note with this usage, the else clause is not required. Here we only want to do something if the condition is true. In Scala you should generally prefer the first approach. It is shorter, cleaner, and leaves with a val, which you can be certain will not be changed after it is created. The first approach is a functional approach while the second is an imperative approach.

In general, the format of the if is as follows:

```
if(condition) expr1 [else expr2]
```

The square brackets here denote that the else and the second expression are optional. They are not part of the syntax. The condition can be replaced by any expression of type Boolean, while expr1 and expr2 can be any expression you want.

In the situation where the expression is complex, you can use curly braces to create a block of code. You can put any code inside of curly braces. This block is itself an expression and the value of the expression is the value of the last statement in the curly braces. You can play with this in the REPL with expressions like this example.

```
scala> {
  | println("First line")
  | 4+5
  | }
First line
res0: Int = 9
```
