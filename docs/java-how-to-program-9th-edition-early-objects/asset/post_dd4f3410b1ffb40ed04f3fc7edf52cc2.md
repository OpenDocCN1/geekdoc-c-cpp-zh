
- The UML's merge (p. 112) symbol joins two flows of activity into one.
- The decision and merge symbols can be distinguished by the number of “incoming” and “outgoing” transition arrows. A decision symbol has (p. 107) one transition arrow pointing to the diamond and two or more transition arrows pointing out from the diamond to indicate possible transitions from that point. Each transition arrow pointing out of a decision symbol has a guard condition. A merge symbol has two or more transition arrows pointing to the diamond and only one transition arrow pointing from the diamond, to indicate multiple activity flows merging to continue the activity. None of the transition arrows associated with a merge symbol has a guard condition.

## Section 4.8 Formulating Algorithms: Counter-Controlled Repetition

- Counter-controlled repetition (p. 113) uses a variable called a counter (or control variable) to control the number of times a set of statements execute.
- Counter-controlled repetition is often called definite repetition (p. 113), because the number of repetitions is known before the loop begins executing.
- A total (p. 114) is a variable used to accumulate the sum of several values. Variables used to store totals are normally initialized to zero before being used in a program.
- A local variable's declaration must appear before the variable is used in that method. A local variable cannot be accessed outside the method in which it's declared.
- Dividing two integers results in integer division (p. 118)—the calculation's fractional part is truncated.

## Section 4.9 Formulating Algorithms: Sentinel-Controlled Repetition

- In sentinel-controlled repetition (p. 118), a special value called a sentinel value (also called a signal value, a dummy value or a flag value) is used to indicate “end of data entry.”
- A sentinel value must be chosen that cannot be confused with an acceptable input value.
- Top-down, stepwise refinement (p. 118) is essential to the development of well-structured programs.
- Division by zero is a logic error.
- To perform a floating-point calculation with integer values, cast (p. 124) one of the integers to type double.
- Java knows how to evaluate only arithmetic expressions in which the operands' types are identical. To ensure this, Java performs an operation called promotion (p. 124) on selected operands.
- The unary cast operator (p. 124) is formed by placing parentheses around the name of a type.

## Section 4.11 Compound Assignment Operators

- The compound assignment operators (p. 130) abbreviate assignment expressions. Statements of the form

variable = variable operator expression;

where operator is one of the binary operators +, -, *, / or %, can be written in the form

variable operator= expression;

- The += operator adds the value of the expression on the right of the operator to the value of the variable on the left of the operator and stores the result in the variable on the left of the operator.

## Section 4.12 Increment and Decrement Operators

- The unary increment operator, ++, and the unary decrement operator, --, add 1 or subtract 1 from the value of a numeric variable (p. 130).
- An increment or decrement operator that's prefixed (p. 131) to a variable is the prefix increment or prefix decrement operator, respectively. An increment or decrement operator that's postfixed (p. 131) to a variable is the postfix increment or postfix decrement operator, respectively.
- Using the prefix increment or decrement operator to add or subtract 1 is known as preincrementing or predecrementing, respectively.
- Preincrementing or predecrementing a variable causes the variable to be incremented or decremented by 1; then the new value of the variable is used in the expression in which it appears.
- Using the postfix increment or decrement operator to add or subtract 1 is known as postincrementing or postdecrementing, respectively.
- Postincrementing or postdecrementing the variable causes its value to be used in the expression in which it appears; then the variable's value is incremented or decremented by 1.
- When incrementing or decrementing a variable in a statement by itself, the prefix and postfix increment have the same effect, and the prefix and postfix decrement have the same effect.

## Section 4.13 Primitive Types

- Java requires all variables to have a type. Thus, Java is referred to as a strongly typed language (p. 134).
- Java uses Unicode characters and IEEE 754 floating-point numbers.

## Self-Review Exercises

### 4.1 Fill in the blanks in each of the following statements:

- a) All programs can be written in terms of three types of control structures: ______, ______ and ______.
- b) The ______ statement is used to execute one action when a condition is true and another when that condition is false.
- c) Repeating a set of instructions a specific number of times is called ______ repetition.
- d) When it's not known in advance how many times a set of statements will be repeated, the ______ value can be used to terminate the repetition.
- e) The ______ structure is built into Java; by default, statements execute in the order they appear.
- f) Instance variables of types char, byte, short, int, long, float and double are all given the value ______ by default.
- g) Java is a(n) ______ language; it requires all variables to have a type.
- h) If the increment operator is ______ to a variable, first the variable is incremented by 1, then its new value is used in the expression.

### 4.2 State whether each of the following is true or false. If false, explain why.

- a) An algorithm is a procedure for solving a problem in terms of the actions to execute and the order in which they execute.
- b) A set of statements contained within a pair of parentheses is called a block.
- c) A selection statement specifies that an action is to be repeated while some condition remains true.
- d) A nested control statement appears in the body of another control statement.
- e) Java provides the arithmetic compound assignment operators +=, -=, *=, /= and %= for abbreviating assignment expressions.
- f) The primitive types (boolean, char, byte, short, int, long, float and double) are portable across only Windows platforms.
- g) Specifying the order in which statements execute in a program is called program control.
- h) The unary cast operator (double) creates a temporary integer copy of its operand.
- i) Instance variables of type boolean are given the value true by default.
- j) Pseudocode helps you think out a program before attempting to write it in a programming language.

### 4.3 Write four different Java statements that each add 1 to integer variable x.

### 4.4 Write Java statements to accomplish each of the following tasks:

- a) Use one statement to assign the sum of x and y to z, then increment x by 1.
- b) Test whether variable count is greater than 10. If it is, print "Count is greater than 10".
- c) Use one statement to decrement the variable x by 1, then subtract it from variable total.
- d) Calculate the remainder after q is divided by divisor, and assign the result to q. Write this statement in two different ways.

### 4.5 Write a Java statement to accomplish each of the following tasks:

- a) Declare variables sum and x to be of type int.
- b) Assign 1 to variable x.
- c) Assign 0 to variable sum.
- d) Add variable x to variable sum, and assign the result to variable sum.
- e) Print "The sum is: ", followed by the value of sum.

### 4.6 Combine the statements that you wrote in Exercise 4.5 into a Java application that calculates and prints the sum of the integers from 1 to 10. Use a while statement to loop through the calculation and increment statements. The loop should terminate when the value of x becomes 11.

### 4.7 Determine the value of the variables in the statement product *= x++; after the calculation is performed. Assume that all variables are type int and initially have the value 5.

### 4.8 Identify and correct the errors in each of the following sets of code:

- a) while ( c <= 5 )
     product *= c;
     ++c;

- b) if ( gender == 1 )
     System.out.println( "Woman" );
     else;
     System.out.println( "Man" );

### 4.9 What is wrong with the following while statement?

```
while ( z >= 0 )
   sum += z;
```

## Answers to Self-Review Exercises

4.1 a) sequence, selection, repetition. b) if...else. c) counter-controlled (or definite). d) sentinel, signal, flag or dummy. e) sequence. f) (0 or zero). g) strongly typed. h) prefixed.

4.2 a) True. b) False. A set of statements contained within a pair of braces ({ and }) is called a block. c) False. A repetition statement specifies that an action is to be repeated while some condition remains true. d) True. e) True. f) False. The primitive types (boolean, char, byte, short, int, long, float and double) are portable across all computer platforms that support Java. g) True. h) False. The unary cast operator (double) creates a temporary floating-point copy of its operand. i) False. Instance variables of type boolean are given the value false by default. j) True.

```
x = x + 1;
++x;
x += 1;
x++;
```
