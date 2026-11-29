
manual line breaks with <br />, or placing a <pre> block around the entire PHP block. This is shown in Example 5.8.

```
<!DOCTYPE html>
<html>
<head><title>My First PHP Page</title></head>
<body>
<?php
print "<p>Hello, World!</p>\n";
print "<p>Escape \'characters\' are the same as in Java!</p>\n";
print "<p>You can have
line breaks in a string</p>\n";
print '<p>A string can use "single-quotes". It\'s cool!</p>';
?>
</body>
</html>
```

Hello, World!

Escape 'characters' are the same as in Java!

You can have line breaks in a string

A string can use 'single-quotes'. It's cool!

### Example 5.8 print statements with paragraph tags

Of course, one might ask why we're using PHP at all, because we could have just placed these paragraphs of text directly into the page as HTML. We technically didn't need PHP to produce this page: its contents aren't dynamic and don't depend on any server-side data. The print statement is more useful when we mix it with variables and other statements seen in the following sections.

## 5.2.2 Types

PHP is a loosely typed language, but every value in PHP still does have a type. PHP's basic types are shown in Table 5.1. A value of one of these types, or a set of operations that computes such a value, is called an expression. In the following sections we'll see several example expressions and the results they compute when executed.

| Type | Description | Examples |
|---|---|---|
| int | integer | 42, -17 |
| float a.k.a. double | real number | 3.14, 2.4e-6 |
| boolean a.k.a. bool | logical value | TRUE, FALSE |
| string | text string | "Hello there", 'how are you' |
| array | 0-based indexed list of elements | |
| object | encapsulation of state and behavior | |
| NULL | the absence of an object | |

You can manually convert between types by *type casting*, though this is often not necessary. A type cast is a forced type conversion, achieved in PHP by writing the desired type in front of the value to convert. When float values are cast to int, they are rounded down. When string values are cast to numeric types, they are converted to the equivalent number if possible, or to 0 if the string isn't numeric. Type casting has high precedence and only applies to the term directly next to it, unless additional parentheses are used. Table 5.2 shows several examples of type casting.

| Expression | Result |
|---|---|
| (int) 2.71 | 2 |
| (int) "2.71" | 2 |
| (float) "2.71" | 2.71 |
| (int) "billybob" | 0 |
| (int) 3 / 2 | 1.5 |
| (int) (3 / 2) | 1 |

Not to get ahead of ourselves, but also PHP has some functions related to examining types. A *function* is much like methods or procedures in other languages; they are named groups of statements that you can execute. Some functions can accept values called *parameters* that affect their behavior. Functions are executed (or *called*) in PHP by writing the function's name, and any needed parameter values between parentheses separated by commas, following the syntax shown in Example 5.9. As in other languages, functions can return result values.

```
name(value, ..., value);
```

### Example 5.9 Syntax template for calling a function

The `gettype` function returns the type of a given value as a string. There is also a set of `is_type` functions that return *boolean* values based on whether a value is of a given type, such as `is_float` which returns TRUE if the value passed to it is of type float and FALSE otherwise. Table 5.3 demonstrates both functions.

| Expression | Result |
|---|---|
| gettype(2.71) | "float" |
| gettype(42) | "int" |
| gettype("42") | "string" |
| is_string("hello") | TRUE |
| is_int(3.14) | FALSE |

### Table 5.3 gettype and is_type examples

We'll explore many other useful built-in functions in the rest of this chapter, as well as how to define your own functions.

## 5.2.3 Arithmetic

PHP supports the usual set of arithmetic operators you would expect from other C-like languages for creating mathematical expressions. Table 5.4 lists these operators.

| Operator | Description |
|---|---|
| + | Addition |
| - | Subtraction, Unary Negation |
| * | Multiplication |
| / | Division |
| % | Modulus |

### Table 5.4 Arithmetic operators

PHP's operators follow expected rules of precedence, such as computing multiplicative results before additive. When an int and float are combined, the result is a float. Unlike in Java or C, when two integers are divided, the result may be a real number. The expressions in Table 5.5 demonstrate these rules.

| Expression | Result |
|---|---|
| 1 + 2.5 | 3.5 |
| 3 / 2 | 1.5 |

### Table 5.5 Arithmetic expressions

PHP has several mathematical functions. They can be used directly in your code without any sort of import statement. Table 5.6 lists a subset of these functions. There are also several math constants to represent useful values such as π and Euler's constant, listed in Table 5.7. Table 5.8 demonstrates several expressions that use the math functions.

Whenever we need to look up the documentation for a built-in PHP function, we just look them up on php.net by Googling for the word "php" plus the name of the function. For example, the Google query "php sqrt" takes you straight to php.net's reference page about the sqrt function.

| Function | Description |
|---|---|
| abs(n) | absolute value |
| ceil(n), floor(n) | ceiling (round up) and floor (round down) |
| cos(a), sin(a), tan(a) | cosine, sine, tangent of the given angle (in radians) |
| log(n), log10(n) | natural logarithm (or logarithm in any base), and log base-10 |
| min, max(a, b, ...) | smallest or largest of a set of values |
| pow(base, exp) | exponentiation |
| rand(), rand(min, max) | random integer in a given range, inclusive |
| round(n), round(n, digits) | round a number to the nearest integer or decimal place |
| sqrt(n) | square root |

### Table 5.6 Math functions

| Constant | Description |
|---|---|
| M_PI | π, 3.14159265..., ratio of a circle's circumference to its diameter |
| M_E | e, 2.7182818..., base of natural logarithms |
| M_LN2 | log_e 2, or 0.693147... |

### Table 5.7 Math constants

| Expression | Result |
|---|---|
| round(3.5) | 4 |
| min(17, 9) | 9 |
| abs(ceil(-3.2)) | 3 |
| max(7.8, 2, 5, round(7.6)) | 8 |
| sqrt(pow(3, 2) + pow(4, 2)) | 5 |

### Table 5.8 Math function expressions

## 5.2.4 Variables

Like most programming languages, PHP supports storing the result of an evaluated expression into a *variable*. A variable name in PHP is always preceded by a $ sign. Variables are declared by assigning them a value. The syntax for variable declarations is shown in Example 5.10. The code in Example 5.11 declares several variables of various types.

```
$name = expression;
```

### Example 5.10 Syntax template for variable declaration/assignment

```
$user_name = "billg";
$age = 16;
$drinking_age = $age + 5;
$php_rocks = TRUE;
$drinking_age = "maybe younger overseas";
```

### Example 5.11 Variable declarations

If you try to use a variable that has not been assigned a value, a default value of 0, 0.0, empty string, or an empty array will be used. The program will continue running, but referring to undeclared variables is considered invalid and will raise a `notice` (a warning message) if you do it.

Variables' types are not declared explicitly. A variable can store a value of any type. In fact, a variable can change types as the program is running, such as the `$drinking_age` variable in the preceding code, which initially stores an integer but later stores a string.

PHP supports the standard set of operators for assigning values to variables and modifying the values stored by variables. These operators are listed in Table 5.9.

| Operator | Description |
| --- | --- |
| = | assign |
| += | add and assign |
| -= | subtract and assign |
| *= | multiply and assign |
| /= | divide and assign |
| %= | modulus and assign |
| .= | concatenate string and assign |
| ++ | increment |
| -- | decrement |

### Table 5.9 Modification/assignment operators

Normally when one variable is assigned to another, it stores a copy of the variable's value. The variables are not linked in any way. But a variable can also store a reference to other variables, by preceding the assignment with an `&` sign. A `reference variable` is simply an alias or pointer to the original variable. Modifying the reference also modifies the original variable.

```
$age = 16;
$alias = &$age;    # $alias refers to $age
$alias++;          # $age now stores 17
```

Parameters and return values may also be references. We'll explore passing parameters by reference later in this chapter.

## 5.2.5 Strings

Strings in PHP are enclosed in either " quotation marks or ' apostrophe characters. (There is one difference between the two, discussed later). Strings can contain the usual escape sequences such as \n for a line break and \\ for a backslash. A string can also span multiple lines. Example 5.12 declares two string variables.
