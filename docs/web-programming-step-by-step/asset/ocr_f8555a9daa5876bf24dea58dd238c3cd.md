# ## 8.2 JavaScript Syntax

Now that we have seen the general idea of how to attach JavaScript code to a web page, in this section we'll explore the syntax of the JavaScript language in much more detail.

# ### 8.2.1 Types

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

# ### 8.2.2 Numbers and Arithmetic

JavaScript has a single Number type to represent both integers and real numbers. One effect of this is that JavaScript (like PHP) always performs real number division even when dividing two integers. For example, while 7 / 2 is 3 in Java, it is 3.5 in JavaScript. If you're curious, all numbers in JavaScript are internally represented as 64-bit floating-point numbers. Table 8.2 gives several examples of number literals.

| 3 | 110 | 52 |
|---|---|---|
| 3.14 | 1042.3567 | 82.4564 |
| .3333333 | 3.1E12 | 2E-12 |

Table 8.2 Some Number literal values

There are also several constants in the Number type representing extreme values. There are constants to represent positive and negative infinity, which are the values that result when you divide by 0 or by -0 respectively. There are also constants representing the largest or smallest possible number values, and a special NaN value that means “not a number.” NaN is the result of invalid numeric com-