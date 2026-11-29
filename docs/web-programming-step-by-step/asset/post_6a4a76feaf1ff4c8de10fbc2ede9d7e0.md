
The DOM exposes some global JavaScript objects that allow you to access the elements of the current web page. One of these is the `document` object. The `document` object represents the entire HTML document and is used to access all the other DOM objects representing each page element.

The `document` object has a `getElementById` method that accepts an `id` string as a parameter and returns the DOM object for the HTML element with that id. If no element with the specified id is found, `null` is returned. The syntax of the method is shown in Example 8.6. (Recall that a *method* is a function that exists inside of an object.)

```
var name = document.getElementById("id of desired element");
```

## Example 8.6 Syntax template for getting a DOM object by ID

Suppose we want to change the code from Example 8.4 so that the magic word of "PLEASE!" will display in the page rather than popping up as an alert. In the code, the button's `onclick` attribute has specified to call the `sayMagicWord` function when clicked. Let's make two changes to this program. First, let's add a paragraph to the HTML with an `id` of `result` with some initial text in it. When the user clicks the button, we want the paragraph's text to change to "PLEASE!" Example 8.7 shows the modification to the HTML.

```
<button onclick="sayMagicWord();">Say the Magic Word</button>
<p id="result">What do you say?</p>
```

![](img/b9238616310716971170a44e5b96fc70_299_0.png)

What do you say?

## Example 8.7 Modified page code with paragraph

Now we'll have to make some changes to our JavaScript code to achieve the desired behavior. (There's a bit of new syntax in this example that we'll explain later in this chapter.) The first line of the new `sayMagicWord` function body calls the `document.getElementById` method to access the DOM object representing our newly added `result` paragraph. This DOM object is stored as a variable named `paragraph`. The second line accesses the `paragraph` object's `innerHTML` property (which represents the text or HTML content inside an element) and sets it to be "PLEASE!" The result is that when the "Say the Magic Word" button is clicked, the text of the paragraph on the page changes from "What do you say?" to "PLEASE!" Example 8.8 shows the code and resulting page appearance after the button is clicked.

```
function sayMagicWord() {
  var paragraph = document.getElementById("result");
  paragraph.innerHTML = "PLEASE!";
}
```

![](img/b9238616310716971170a44e5b96fc70_299_1.png)

## Example 8.8 Modified sayMagicWord function and resulting click behavior

It's important to understand that the above code does not permanently modify the web page. If some other user visits the page later, or if you refresh the page, the paragraph will go back to its original message of "What do you say?" The changes made to the page using the DOM affect only what the current user sees in the browser on that viewing of the page. If we want to make more permanent changes to page content, we'll have to learn more about JavaScript and Ajax in subsequent chapters.

There are ways to access and manipulate DOM elements other than by id. We will explore this in much more detail in the next chapter. For now, document.getElementById is our choice.

# Self-Check

- 1. When and where does a JavaScript program execute, as opposed to a PHP program?
- 2. What is an event? What's the difference between event driven and normal programming?
- 3. Write a line of HTML code that attaches a JavaScript file example.js to a web page.
- 4. What does the alert JavaScript function do?
- 5. What is the Document Object Model (DOM)? How can you use the DOM to modify the contents of a web page?

## 8.2 JavaScript Syntax

Now that we have seen the general idea of how to attach JavaScript code to a web page, in this section we'll explore the syntax of the JavaScript language in much more detail.

### 8.2.1 Types

JavaScript contains eight fundamental types, shown in Table 8.1. We'll discuss most of these in the upcoming sections, saving arrays and objects for a bit later in the chapter.

| Type | Description | Examples |
|---|---|---|
| Number | integer or real number | 42, -17, 3.14, 2.4e-6 |
| Boolean | logical value | true, false |
| String | text string | "Hello there", 'how are you' |
| Array | indexed list of elements | [12, 17, -5, 42] |
| Object | entity containing data and behavior | {name: "Marty", age: 12} |
| function | group of statements to execute | function message() { alert("Hello, world!"); } |
| null | an empty value | null |
| undefined | the lack of a value; an undefined value | undefined |

Table 8.1 JavaScript's types

Like PHP and many other web languages, JavaScript is loosely and dynamically typed. This means that you almost never need to specify types in expressions. JavaScript also converts transparently between types as needed in many cases.

### 8.2.2 Numbers and Arithmetic

JavaScript has a single Number type to represent both integers and real numbers. One effect of this is that JavaScript (like PHP) always performs real number division even when dividing two integers. For example, while 7 / 2 is 3 in Java, it is 3.5 in JavaScript. If you're curious, all numbers in JavaScript are internally represented as 64-bit floating-point numbers. Table 8.2 gives several examples of number literals.

| 3 | 110 | 52 |
|---|---|---|
| 3.14 | 1042.3567 | 82.4564 |
| .3333333 | 3.1E12 | 2E-12 |

Table 8.2 Some Number literal values

There are also several constants in the Number type representing extreme values. There are constants to represent positive and negative infinity, which are the values that result when you divide by 0 or by -0 respectively. There are also constants representing the largest or smallest possible number values, and a special NaN value that means “not a number.” NaN is the result of invalid numeric computations such as 1 / "hello". These constants are listed in Table 8.3. You can test whether a number is NaN by passing it to JavaScript's isNaN function.

| Constant | Description |
| :--- | :--- |
| Number.MAX_VALUE | Largest possible finite number value |
| Number.MIN_VALUE | Smallest possible finite number value |
| Number.NaN (or just NaN) | Not a number |
| Number.NEGATIVE_INFINITY | Value of out of range of negative numbers |
| Number.POSITIVE_INFINITY (or just Infinity) | Value of out of range of positive numbers |

Table 8.3 Number constant values

A JavaScript expression is a value or a set of operations that computes a value. The value can be a number, string, or other type. Expressions and operators in JavaScript generally work as they do in other high-level programming languages.

expression
A value or set of operations that computes a value.

JavaScript supports the expected set of arithmetic operators from other C-like languages. If the two operands supplied are not of Number type, JavaScript automatically attempts to convert them into the Number type. This most frequently happens when one of the operands is a string. If JavaScript is unable to convert one of the operands into a numerical value, the value NaN is the result. JavaScript's arithmetic operators are listed in Table 8.4. Example expressions are shown in Table 8.5.

| Operator | Description |
| :--- | :--- |
| + | Addition |
| - | Subtraction, Unary Negation |
| * | Multiplication |
| / | Division |
| % | Modulus |

Table 8.4 Arithmetic operators

| Expression | Result |
| :--- | :--- |
| 5 * 8 | 40 |
| 1 + 2.5 | 3.5 |
| 5 / 8 | 0.625 |
| 1 / 0 | Infinity |
| 10 / "oops" | NaN |

Table 8.5 Arithmetic expressions

### 8.2.3 Variables

A variable in JavaScript is much the same thing as in other high level programming languages: a named piece of memory for storing a value. JavaScript variable names are case-sensitive and can consist of letters, numbers, and underscores, but must start either with a letter or an underscore.

To declare and initialize a variable you begin the declaration with the keyword var followed by the variable name, an equals sign, and the value to store in the variable, as shown in Example 8.9. We briefly saw this syntax in our earlier “say please” DOM example.

```
var name = value;
```

## Example 8.9 Syntax template for variable declaration/initialization statement

### loose typing

JavaScript's syntax where values do have types, but they do not need to be declared or stated in most code.

Notice that the type of the variable is not specified. Unlike in many other programming languages, in JavaScript variables are loosely typed. It's not that the variable has no type; it's that the programmer doesn't have to explicitly say what type it is. JavaScript determines the type dynamically based on the kind of value you assign to the variable.

The variable declaration and assignment is an example of a JavaScript statement. A statement is a single command to be executed, the fundamental unit of execution of most programming languages.

JavaScript statements don't have to end with semicolons; unlike in many other languages, the semicolon is optional. If you omit semicolons on your statements, JavaScript uses a procedure called Automatic Semicolon Insertion (ASI) to infer where semicolons ought to be and automatically insert them for you. But most JavaScript programmers do include the semicolons by convention, and we strongly recommend using them. This is for reasons of familiarity and to avoid subtle bugs that can occur when ASI doesn't do what you want. We'll use semicolons after all statements in our examples.

To assign a different value to a variable later, use an assignment statement with the = operator. You don't need to write the word var when reassigning the variable a new value, but the code will still work the same if you do write var. Example 8.10 shows the syntax for assignment.

```
name = value;
```

## Example 8.10 Syntax template for assignment statement

In Example 8.11, the variable theAnswer is of a different type on each line. On the first line, we assign the variable a value of Number type. Then on the second line it is assigned a value of String type. This is legal since the type of the variable is bound at assignment, not at declaration.

```
var theAnswer = 42;
theAnswer = "Jessica";
```

## Example 8.11 Variable changing types

### implicit declaration

Behavior where a variable can be assigned without having previously declared.

It's also legal to declare a variable without the var keyword; this is called an implicit variable declaration as opposed to an explicit declaration. We don't recommend implicit declaration because it can make it harder to tell the programmer's intent; did you mean to declare the variable or merely to change its value? Also implicit declarations have different scoping rules in some cases, which we'll discuss later. Example 8.12 demonstrates such a declaration.
