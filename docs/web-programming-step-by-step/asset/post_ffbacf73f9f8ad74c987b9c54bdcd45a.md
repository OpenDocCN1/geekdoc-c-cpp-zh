
| Operator | Meaning | Description |
|---|---|---|
| value1 && value2 | AND | true if both values are "truthy" |
| value1 || value2 | OR | true if either value (or both) is "truthy" |
| !value | NOT (Negation) | true if the value is "falsey" |

### Table 8.18 Logical operators

When these operators have Boolean values as their operands, they work just as in Java and C. JavaScript performs short-circuit evaluation of the && and || operators as seen in other languages. In other words, if the left operand of an && evaluates to false or if the left operand of an || evaluates to true, the result of the overall test is already known, so the right operand is not evaluated.

Unlike in other programming languages, JavaScript's && and || can produce non-boolean results if they have non-boolean operands. When && is used with non-boolean values, it will return the left hand operand if it can be converted to false and otherwise returns the right hand operand.

```javascript
var a = 15 && 30;      // a is 30
var b = "Tea" && "Coffee"; // b is "Coffee"
var c = null && "Coffee";    // c is null
var d = "Coffee" && "";      // d is ""
```

### Example 8.37 The && operator

When || is used with non-Boolean values, it will return the left hand operand if it can be converted to true and otherwise returns the value of the right hand operand. Because of this behavior, the || operator is also called the "default operator". We can use || in situations where we want to assign a variable a value if and only if it is valid (not null, undefined, or some other falsey value) when otherwise we'd want to assign it a default value. Example 8.38 shows some examples of ||.

```javascript
var s = "Espresso";
var n = null;
var e = s || "Coffee"; // e is "Espresso"
var f = n || "Coffee"; // f is "Coffee"
var g = n || s;        // g is "Espresso"
var h = 0 || n;        // h is null
```

### Example 8.38 The || operator

A clever way to use this "default operator" concept is to provide a default value in case of failure. For example, the code in Example 8.39 causes the program to use a donation amount of $5.00 if the user has typed an empty or invalid value into the donationamount text box.

```javascript
var textField = document.getElementById("donationamount");
var donation = textField.value || 5.00;
```

### Example 8.39 Using the || operator to provide a default value

The ! operator always produces a Boolean value. It evaluates to false if its single operand is truthy; otherwise, it evaluates to true.

Logical operators have very low precedence but higher precedence than assignment operators. Furthermore, && has higher precedence than ||. Now that we have discussed many of the basic JavaScript operators, we can list a full table of precedence of all common operators. Table 8.19 lists them in decreasing order.

| Category | Operator(s) |
|---|---|
| Member | . [ ] |
| Call/create instance | () new |
| Negation and increment | ! - ++ -- |
| Multiply/divide | * / % |
| Addition/subtraction | + - |
| Relational | < <= > >= |
| Equality | == != === !== |
| Logical AND | && |
| Logical OR | || |
| Assignment | = += -= *= /= %= |

### Table 8.19 Operator precedence (decreasing order)

## 8.3.5 While Loops

A while loop is another statement like the for loop that is used to achieve repetition. Unlike for loops, while loops are most often used for what is called indefinite repetition, where the number of repetitions is not known in advance. The syntax and behavior of the while loop in JavaScript is the same as what you would expect from Java, C, or C++, and is shown in Example 8.40.

```javascript
while (test) {
 statements;
 }
```

### Example 8.40 Syntax template for while loop

For example, Example 8.41 uses a while loop to find the next 10 leap years after a given year typed by the user. Recall that a leap year is one that is divisible by 4, except for multiples of 100 that are not divisible by 400 (such as 1900 and 2100). A while loop is appropriate to solve this problem because we must check each year after the one typed by the user, and we don't know exactly how many years we'll need to test before we'll find the 10th leap year.

```html
<h1>Leap Years</h1>
<p>Type a year:</p>
<div>
<input id="year" type="text" size="24" />
<button onclick="leapYears();">Compute Leap Years</button> <br />
<span id="output"></span>
</div>
```

```javascript
// Displays the next 10 leap years after a given year.
function leapYears() {
 var input = document.getElementById("year");
 var year = parseInt(input.value);
 var output = document.getElementById("output");
 output.innerHTML = "Next 10 leap years after " + year + ": ";
 var count = 0;
 while (count < 10) {
 if (year % 400 == 0 || (year % 100 != 0 && year % 4 == 0)) {
 count++;
 output.innerHTML += " " + year;
 }
 year++;
 }
}
```

### Leap Years

Type a year.

![](img/b9238616310716971170a44e5b96fc70_329_0.png)

### Example 8.41 while loop

JavaScript also has do/while loops, using the same syntax and behavior as C and Java. A do/while loop performs its test at the end of each pass of the loop rather than at the start, so it is guaranteed to execute its body at least once. The syntax is shown in Example 8.42, but we will not cover do/while in detail.

```javascript
do {
 statements;
 while (test);
}
```

### Example 8.42 Syntax template for do/while loop

### Self-Check

- 14. Why does JavaScript have both an == and === operator? What is the difference?

- 15. Are each of the following expressions "truthy" or "falsey"?
  - 0.000
  - "no"
  - null
  - ""
  - "false"
  - parseInt(0.97)
  - 42 / "ten"

- 16. What value is stored in each variable in each of the following expressions?
  - var a = 2 || 3;
  - var b = 0 || 42;
  - var c = 0 && 42;
  - var d = "you" && "me";
  - var e = "ok" && null;
  - var f = "" && "0" || "1";
  - var g = null || 1 || null || 2;

- 17. Write a better version of the following code with a more concise if test:

```javascript
if (amount == null || amount == undefined) {
 var warning = document.getElementById("warningarea");
 warning.innerHTML = "You did not type an amount! Try again.");
}
```

## 8.4 Advanced JavaScript Syntax

In this section we cover some of the more advanced syntax of JavaScript, such as subtleties of variable scope, arrays for storing lists of data, functions that use parameters and return values, and dialog boxes for user input.

## 8.4.1 Scope and Global Variables

- **local variable**: One that exists only within a particular function.
- **global variable**: One that can be seen and modified by any JavaScript code on the page.

In JavaScript, there are two types of variable scope: local and global. A local variable is one that is declared with the var keyword inside of a function. A local variable is only available inside the function in which it was declared. A global variable is declared outside a function or implicitly declared. Even variables that are implicitly declared within a function are considered global variables. Global variables are usually declared at the top of a JavaScript file so they are easy to find and notice. Because implicitly declared variables are always global, we highly recommend you always use var to declare your variables. Declaring variables with var, especially those within functions, can prevent confusing bugs where the programmer intends to have two local variables in two separate functions with the same name, but gets one global variable with the common name because the programmer used implicit declaration. Example 8.43 shows a mixture of global and local variables and the behavior of each.

```javascript
var a = 2;              // global variable

// out here, a = 2, b = undefined, c = undefined

function scopeTest() {
  a = 2 * 2;
  b = 3;              // implicitly declared (global) by assignment
  var c = 8;          // local variable
} // in here, a = 4, b = 3, c = 8

scopeTest();

// out here, a = 4, b = 3, c = undefined
```

### Example 8.43 Global and local variables

It should be noted that in most languages global variables are considered poor style, and in JavaScript we try to minimize their use as much as possible. Sometimes a global variable is the best way to store a long-lived piece of data that we want to exist outside of any particular function, but programs with lots of global variables usually show a lack of understanding of proper ways to share data between functions, such as parameters and returns, which we'll discuss later in this section.

## 8.4.2 Arrays

JavaScript provides an Array type; an array stores an indexed list of values. The syntax for creating an array is shown in Example 8.44.
