
## Choosing Variable Names

As a reminder, _variables_ are named containers that can store data (for example, a number, a text string, or an object). As you learned earlier in this book, every variable has a unique name of your choosing. However, there are rules you must follow when choosing a variable name:

- Variable names can include letters of the alphabet, both upper- and lowercase. They can also include the digits 0–9 and the underscore ( _ ) character.
- Variable names cannot include spaces or any other punctuation characters.
- The first character of the variable name must be either a letter or an underscore.
- Variable names are case sensitive—totalnum, Totalnum, and TotalNum are interpreted as separate variable names.
- There is no official limit on the length of variable names, but they must fit on one line. Frankly, if your variable names are longer than that—or even longer than 25 or so characters—you might consider a different naming convention.

Using these rules, the following are examples of valid variable names:

```
total_number_of_fish
LastInvoiceNumber
temp1
a
_var39
```

### NOTE

You can choose to use either friendly, easy-to-read names or completely cryptic ones. Do yourself a favor: Use longer (but not too long), friendly names whenever possible. Although you might remember the difference between a, b, x, and x1 right now, you might not after a few days away from the code, and someone who isn’t you most certainly won’t understand your cryptic naming convention without some documentation.

## Using Local and Global Variables

Some computer languages require you to declare a variable before you use it. JavaScript includes the `var` keyword, which can be used to declare a variable. You can omit `var` in many cases; the variable is still declared the first time you assign a value to it.

To understand where to declare a variable, you will need to understand the concept of scope. A variable’s scope is the area of the script in which that variable can be used. There are two types of variables:

- Global variables have the entire script (and other scripts in the same HTML document) as their scope. They can be used anywhere, even within functions.
- Local variables have a single use as their scope. They can be used only within the function where they are created.

To create a global variable, you declare (and define) it in the main script, outside any functions. You can use the var keyword to declare (and define) the variable, as in this example:

```
var students = 25;
```

This statement declares (and defines) a variable called students and assigns it a value of 25. If this statement is used outside functions, it creates a global variable. The var keyword is optional in this case, so this statement is equivalent to the preceding one:

```
students = 25;
```

Before you get in the habit of omitting the var keyword, be sure you understand exactly when it’s required. It’s actually a good idea to always use the var keyword—you’ll avoid errors and make your script easier to read, and it won’t usually cause any trouble.

A local variable belongs to a particular function. Any variable you declare with the var keyword in a function is a local variable. Additionally, the variables in the function’s parameter list are always local variables.

To create a local variable within a function, you must use the var keyword. This forces JavaScript to create a local variable, even if there is a global variable with the same name. However, try to keep your variable names distinct, even if you are using them in different scopes.

You should now understand the difference between local and global variables. If you’re still a bit confused, don’t worry—if you use the var keyword every time, you’ll usually end up with the right type of variable.

## Assigning Values to Variables

As you learned in Chapter 4, “Introducing JavaScript,” you use the equal sign to assign a value to a variable. For example, this statement assigns the value 40 to the variable lines:

```
var lines = 40;
```

You can use any expression to the right of the equal sign, including other variables. You have used this syntax earlier to add 1 to a variable:

```
lines = lines + 1;
```

Because incrementing or decrementing variables is quite common, JavaScript includes two types of shorthand for this syntax. The first is the += operator, which enables you to create the following shorter version of the preceding example:

```
lines += 1;
```

Similarly, you can subtract a number from a variable using the -= operator:

```
lines -= 1;
```

If you still think that's too much to type, JavaScript also includes the increment and decrement operators, ++ and --. This statement adds 1 to the value of lines:

```
lines++;
```

Similarly, this statement subtracts 1 from the value of lines:

```
lines--;
```

You can alternatively use the ++ or -- operator before a variable name, as in ++lines. However, these are not identical. The difference is in when the increment or decrement happens:

- If the operator is after the variable name, the increment or decrement happens after the current expression is evaluated.
- If the operator is before the variable name, the increment or decrement happens before the current expression is evaluated.

This difference is an issue only when you use the variable in an expression and increment or decrement it in the same statement. As an example, suppose you have assigned the lines variable the value 40. The following two statements have different effects:

```
alert(lines++);
alert(++lines);
```

The first statement displays an alert with the value 40, and then increments lines to 41. The second statement first increments lines to 41, then displays an alert with the value 41.

### NOTE

The increment and decrement operators are strictly for your convenience. If it makes more sense to you to stick to lines = lines + 1, do it—your script won’t suffer.

## Understanding Expressions and Operators

An expression is a combination of variables and values that the JavaScript interpreter can evaluate to a single value, like 2 + 2 = 4. The characters that are used to combine these values, such as + and /, are called operators.

### TIP

Along with variables and constant values, expressions can also include function calls that return results.

## Using JavaScript Operators

In the basic JavaScript examples so far in this book, you’ve already used some operators, such as the + sign (addition) and the increment and decrement operators. Table 7.1 lists some of the most important (and common) operators used in JavaScript expressions.

| Operator | Description | Example |
|---|---|---|
| + | Concatenate (combine) strings | message="this is " + " a test"; |
| + | Add | result = 5 + 7; |
| - | Subtract | score = score - 1; |
| * | Multiply | total = quantity * price; |
| / | Divide | average = sum / 4; |
| % | Modulo (remainder) | remainder = sum % 4; |
| ++ | Increment | tries++; |
| -- | Decrement | total--; |

Along with these, there are also many other operators used in conditional statements—you’ll learn about these in Chapter 8, “JavaScript Fundamentals: Functions, Objects, and Flow Control.”

## Operator Precedence

When you use more than one operator in an expression, JavaScript uses rules of operator precedence to decide how to calculate the value. Table 7.1 lists the operators from lowest to highest precedence, and operators with highest precedence are evaluated first. For example, consider this statement:

```
result = 4 + 5 * 3;
```

If you try to calculate this result, there are two ways to do it. It could multiply 5 * 3 first and then add 4 (result: 19) or add 4 + 5 first and then multiply by 3 (result: 27). JavaScript solves this dilemma by following the precedence rules: Because multiplication has a higher precedence than addition, it first multiplies 5 * 3 and then adds 4, producing a result of 19.

### NOTE

If you're familiar with any other programming languages, you'll find that the operators and precedence in JavaScript work, for the most part, the same way as those in C, C++, and Java, as well as web scripting languages such as PHP.

Sometimes operator precedence doesn't produce the result you want. For example, consider this statement:

```
result = a + b + c + d / 4;
```

This is an attempt to average four numbers by adding them all together and then dividing by 4. However, because JavaScript gives division a higher precedence than addition, it will divide the d variable by 4 before adding the other numbers, producing an incorrect result.

You can control precedence by using parentheses. Here's the working statement to calculate an average:

```
result = (a + b + c + d) / 4;
```

The parentheses ensure that the four variables are added first and then the sum is divided by 4.

### TIP

If you're unsure about operator precedence, you can use parentheses to make sure things work the way you expect and to make your script more readable.

## Data Types in JavaScript

In some computer languages, you have to specify the type of data a variable will store (for example, a number or a string). In JavaScript, you don't need to specify a data type in most cases. However, you should know the types of data JavaScript can deal with.

These are the basic JavaScript data types:

- Numbers, such as 3, 25, and 1.4142138. JavaScript supports both integers and floating-point numbers.
- Boolean, or logical values. These can have one of two values: true or false. These are useful for indicating whether a certain condition is true.
