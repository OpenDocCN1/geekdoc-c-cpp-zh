
## CHAPTER 18
## Controlling Flow with Conditions and Loops

Statements in a JavaScript program generally execute in the order in which they appear, one after the other. Because this isn't always practical, most programming languages provide flow control statements that let you control the order in which code is executed. Functions, which you learned about in the previous chapter, are one type of flow control—although a function might be defined first in your code, its statements can be executed anywhere in the script.

In this chapter, you'll look at two other types of flow control in JavaScript: conditions, which allow a choice of different options depending on a value, and loops, which allow repetitive statements.

### The if Statement

One of the most important features of a computer language is the capability to test and compare values. This allows your scripts to behave differently based on the values of variables or based on input from the user.

The if statement is the main conditional statement in JavaScript. This statement means much the same in JavaScript as it does in English—for example, here is a typical conditional statement in English:

> If the phone rings, answer it.

This statement consists of two parts: a condition (If the phone rings) and an action (answer it). The if statement in JavaScript works much the same way. Here is an example of a basic if statement:

```
if (a == 1) window.alert("Found a 1");
```

### WHAT YOU'LL LEARN IN THIS CHAPTER:

- How to test variables with the if statement
- How to use various operators to compare values
- How to use logical operators to combine conditions
- How to use alternative conditions with else
- How to create expressions with conditional operators
- How to test for multiple conditions
- How to perform repeated statements with the for loop
- How to use while for a different type of loop
- How to use do...while loops
- How to create infinite loops (and why you shouldn't)
- How to escape from loops and continuing loops
- How to loop through an array's properties

This statement includes a condition (if a equals 1) and an action (display a message). This statement checks the variable a and, if it has a value of 1, displays an alert message. Otherwise, it does nothing.

If you use an if statement like the preceding example, you can use a single statement as the action. You can also use multiple statements for the action by enclosing them in braces ({}), as shown here:

```
if (a == 1) {
    window.alert("Found a 1!");
    a = 0;
}
```

This block of statements checks the variable a once again. If it finds a value of 1, it displays a message and sets a back to 0.

**NOTE**
Either side of the conditional expression can be a variable, a constant, or an expression. You can compare a variable and a value or compare two variables. (You can compare two constants, but there's usually no reason to.)

**CAUTION**
Be sure not to confuse the equality operator (==) with the assignment operator (=), even though they both might be read as “equals.” Remember to use = when assigning a value to a variable. When comparing values, confusing these two is one of the most common mistakes in JavaScript programming.

## Conditional Operators

The action part of an if statement can include any of the JavaScript statements you’ve already learned (and any others, for that matter), but the condition part of the statement uses its own syntax. This is called a conditional expression.

A conditional expression usually includes two values to be compared (in the preceding example, the values were a and 1). These values can be variables, constants, or even expressions in themselves.

Between the two values to be compared is a conditional operator. This operator tells JavaScript how to compare the two values. For instance, the == operator is used to test whether the two values are equal. A variety of conditional operators is available:

- === Is equal to
- !== Is not equal to
- < Is less than
- > Is greater than
- >= Is greater than or equal to
- <= Is less than or equal to

## Combining Conditions with Logical Operators

Often, you'll want to check a variable for more than one possible value or check more than one variable at once. JavaScript includes logical operators, also known as Boolean operators, for this purpose. For example, the following two statements check different conditions and use the same action:

```
if (phone == "") window.alert("error!");
if (email == "") window.alert("error!");
```

Using a logical operator, you can combine them into a single statement:

```
if ((phone == "") || (email == "")) window.alert("Something's Missing!");
```

This statement uses the logical Or operator (||) to combine the conditions. Translated to English, this would be, "If the phone number is blank or the email address is blank, display an error message."

An additional logical operator is the And operator, &&. Consider this statement:

```
if ((phone == "") && (email == "")) window.alert("Both are Missing!");
```

This statement uses &&, so the error message will only be displayed if both the email address and phone number variables are blank. (In this particular case, Or is a better choice.)

The third logical operator is the exclamation mark (!), which means Not. It can be used to invert an expression—in other words, a true expression would become false, and a false one would become true. For example, here's a statement that uses the Not operator:

```
if ((!phone == "")) alert("phone is OK");
```

In this statement, the ! (Not) operator inverts the condition, so the action of the if statement is executed only if the phone number variable is not blank. The extra parentheses are necessary because all JavaScript conditions must be in parentheses. You could also use the != (Not equal) operator to simplify this statement:

```
if (phone != "") alert("phone is OK");
```

As with the previous statement, this alerts you if the phone number field is not blank.

**TIP**
If the JavaScript interpreter discovers the answer to a conditional expression before reaching the end, it does not evaluate the rest of the condition.
For example, if the first of two conditions separated by the && operator is false, the second is not evaluated. You can take advantage of this to improve the speed of your scripts.

**TIP**
The logical operators are powerful, but it's easy to accidentally create an impossible condition with them. For example, the condition (a < 10) && (a > 20) might look correct at first glance. However, if you read it aloud, you get "if a is less than 10 and a is greater than 20"—an impossibility in our universe. In this case, or (||) should have been used.

## The else Keyword

An additional feature of the if statement is the else keyword. Much like its English equivalent, else tells the JavaScript interpreter what to do if the condition isn’t true. The following is a simple example of the else keyword in action:

```
if (a == 1) {
    alert("Found a 1!");
    a = 0;
} else {
    alert("Incorrect value: " + a);
}
```

This is a modified version of the previous example. This displays a message and resets the variable a if the condition is met. If the condition is not met (if not a 1), a different message is displayed.

> NOTE
> Like the if statement, else can be followed either by a single action statement or by a number of statements enclosed in braces.

## Using Shorthand Conditional Expressions

In addition to the if statement, JavaScript provides a shorthand type of conditional expression that you can use to make quick decisions. This uses a peculiar syntax that is also found in other languages, such as C. A conditional expression looks like this:

```
variable = (condition) ? (true action) : (false action);
```

This assigns one of two values to the variable: one if the condition is true, and another if it is false. Here is an example of a conditional expression:

```
value = (a == 1) ? 1 : 0;
```

This statement might look confusing, but it is equivalent to the following if statement:

```
if (a == 1) {
    value = 1;
} else {
    value = 0;
}
```

In other words, the value after the question mark (?) will be used if the condition is true, and the value after the colon (:) will be used if the condition is false. The colon represents the else portion of this statement and, like the else portion of the if statement, is optional.
