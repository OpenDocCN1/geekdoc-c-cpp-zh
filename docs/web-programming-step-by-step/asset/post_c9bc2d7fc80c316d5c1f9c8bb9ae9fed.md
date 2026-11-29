
## 8.2.7 Strings

JavaScript strings represent sequences of characters. Unlike C or Java, there is no char type to represent individual characters; even a single character is represented as a string.

JavaScript string literals can be specified with either single quotes such as 'Hola' or double quotes such as "Salut". There is no difference between the two except the fact that if you want an apostrophe inside a single-quoted string, you must escape it as \', while in a double-quoted string if you want a quotation mark you must escape it as \". We generally use double-quoted strings in our examples.

Other special characters within a JavaScript string literal, such as ' and ", can be escaped with a backslash just like in Java and C. Table 8.9 lists the common escape sequences.

| Name | Escape Sequence |
| --- | --- |
| single quote | \' |
| double quote | \" |
| backslash | \\ |
| new line | \n |
| horizontal tab | \t |

Strings are concatenated (joined together) with the + operator. For example, "hello" + "there" produces "hellothere". When you concatenate strings with numbers, JavaScript will convert the numbers to strings as needed. For example, 1 + "2" produces the string "12". When + operators occur multiple times in the same expression, they are evaluated left to right.

| Expression | Result |
| --- | --- |
| 1 + "2" | "12" |
| 1 + 3 + "5" + 7 + 9 | "4579" |
| 1 + (3 + "5") + (7 + 9) | "13516" |

String concatenation with the + operator can cause some unexpected bugs. For example, let's revisit the multiplier example from a previous section, but let's convert it into an adder. The user will type numbers in two text boxes, and after pressing a button, the two numbers will be added and the result shown on the page. Example 8.20 shows the HTML code, modified from the multiplier code.

```
<h1>The Amazing Adder</h1>
<div>
<input id="num1" type="text" size="3" /> +
<input id="num2" type="text" size="3" /> =
<span id="answer"></span><br />
<button onclick="compute();">Compute!</button>
</div>
```

### The Amazing Adder

![](img/b9238616310716971170a44e5b96fc70_314_0.png)

Example 8.20 Adder HTML code

One might assume that the only change to be made to the JavaScript code is to replace the * operator with a +, as shown in Example 8.21. But the code doesn't work. As shown in the screenshot, JavaScript appears to have some serious math issues: It reports that 6 plus 7 equals 67!

```
function compute() {
var input1 = document.getElementById("num1");
var input2 = document.getElementById("num2");
var answer = document.getElementById("answer");
var result = input1.value + input2.value; // add, not multiply
answer.innerHTML = result;
}
```

### The Amazing Adder

![](img/b9238616310716971170a44e5b96fc70_314_1.png)

Example 8.21 Adder JavaScript code, incorrect version

The reason the math is incorrect is that JavaScript isn't performing numeric computations at all, but rather string concatenations. The value attribute of a DOM object is actually represented as a string. When we write input1.value + input2.value, we are actually concatenating the strings "6" + "7", which results in the string "67". You may wonder why we didn't encounter this bug earlier with the similar Amazing Multiplier program. The answer is that JavaScript doesn't have a * operator for strings, so when you multiply strings it converts them to numbers, producing the result we wanted. With +, JavaScript assumes we want string concatenation, so we're not so lucky.

To get a numeric addition, we'll need to convert these strings into integers. This can be done with JavaScript's parseInt function, which accepts a value as a parameter and returns an integer. If the value is a non-numeric string such as "Jimmy", parseInt returns NaN.

| Function | parseInt(value) | parseFloat(value) |
| --- | --- | --- |
| | parseInt(value, base) | parseFloat(value, base) |
| Description | Converts a value into an integer or real number and returns the integer (returns NaN if the value cannot be converted to a number); can pass an optional base (default is base 10) | |

The parseInt and parseFloat functions are able to convert any string into a number so long as its first meaningful characters are numbers. Table 8.11 shows several example calls.

| Expression | Result |
| --- | --- |
| parseInt("42") | 42 |
| parseInt("12pt font") | 12 |
| parseInt(" 4ever young!") | 4 |
| parseInt("") | NaN |
| parseInt("Sacha Baron Cohen") | NaN |
| parseInt("2.56") | 2 |
| parseFloat("2.56") | 2.56 |
| parseFloat("3.14159pp09348") | 3.14159 |
| parseFloat("000000000.0000") | 0 |

One subtlety of parseInt is that it doesn't always work as expected when you pass it a string with a leading zero. For example, parseInt("0123") surprisingly returns 83. This is because the function assumes strings beginning with 0 are actually numbers in base-8 (octal) number system, which may not be what you intended. If you encounter this problem, pass a second parameter of 10 to parseInt to force it to use base-10. The call parseInt("0123", 10) returns 123.

Armed with knowledge of parseInt, we can correct the error in our adding program. By calling parseInt on each of the input box values we retrieve, we will achieve a numeric addition. Example 8.22 shows the code and the resulting behavior in the browser.

```
var result = parseInt(input1.value) + parseInt(input2.value);
```

### The Amazing Adder

![](img/b9238616310716971170a44e5b96fc70_315_0.png)

Example 8.22 Adder JavaScript code, correct version

## String Properties and Methods

In JavaScript, every value is also an object, meaning that it may contain properties and methods that you can access in your code. The syntax for accessing properties and methods of objects is the same as Java's and are shown in Example 8.23.

```
object.property
object.method(parameters)
```

### Example 8.23 Syntax template for object properties and methods

String objects provide a number of useful properties and methods. To find the length of a string, use its length property. Empty strings have length 0.

```
var name = "L. Croft";
var len = name.length; // len = 8
```

### Example 8.24 String length property

In addition to the length property, there are a number of methods that the String object provides. A subset of these methods is listed in Table 8.12. Several of these methods have optional parameters; in such cases, the Method Name column lists each way of calling the method. The optional parameters may be included if so desired; if omitted, reasonable default values will be chosen.

| Method Name | Description |
| :--- | :--- |
| charAt(index) | Returns the character at the specified index |
| charCodeAt(index) | Returns the ASCII numeric value of a character |
| String.fromCharCode(value) | Converts an ASCII numeric value into a string |
| indexOf(searchStr) indexOf(searchStr, fromIndex) | Returns the index within the calling string of the first occurrence of search string, or -1 if not found. Starts at index 0 unless fromIndex is specified |
| split(delimiter) split(delimiter, howMany) | Breaks into an array of strings using a delimiter. Returns all matches unless howMany is specified |
| substring(start) substring(start, stop) | Returns the characters between two specified indices. Grabs characters until the end of the string unless stop is specified |
| toLowerCase() | Returns the calling string converted to lower case |
| toUpperCase() | Returns the calling string converted to uppercase |
| trim() | Returns string without leading/trailing whitespace |

### Table 8.12 Useful String methods

## Example Program: Name Converter

Let's write a small program that uses string methods. This program will allow the user to type his/her name in a (firstName lastName) format, then once the user clicks a button, the name will be converted into (LAST NAME, firstInitial) format. Example 8.25 shows the relevant HTML code, including an input box with an id for holding the name, and a button with an onclick attribute. The example also shows a screenshot of the page appearance after a name is typed into the box.

```
<h1>Name Converter</h1>
<p>Type your name:</p>
<div>
<input id="name" type="text" size="24" />
<button onclick="convertName();">Convert to Last, First</button>
</div>
```

### Name Converter

Type your name:

![](img/b9238616310716971170a44e5b96fc70_317_0.png)

### Example 8.25 Name converter HTML code

In the JavaScript code we attach to this page, we'll fetch the text from the name box and manipulate that text. First we'll split it into a first and last name using the substring and indexOf methods. Then we'll capitalize the last name using the toUpperCase method and grab the first initial of the first name with the charAt method. Lastly we'll inject the text back into the page as the value of the name box. Example 8.26 shows the complete JavaScript code and the page behavior when a name is typed and the button is clicked.

```
// Converts a name in first-last order to last, first order.
function convertName() {
var input = document.getElementById("name");
var name = input.value;
var spaceIndex = name.indexOf(" ");
var firstName = name.substring(0, spaceIndex);
var lastName = name.substring(spaceIndex + 1);
lastName = lastName.toUpperCase();
var firstInitial = firstName.charAt(0);
input.value = lastName + ", " + firstInitial + ".";
}
```

### Name Converter

Type your name:

![](img/b9238616310716971170a44e5b96fc70_317_1.png)

### Example 8.26 Name converter JavaScript code

In addition to accessing characters through the charAt method, you can also treat a string as an array of characters where each index corresponds to an individual character using the [] operator. Although this method of accessing characters of a string is intuitive and popular, it is not part of the ECMAScript specification, so some browsers (chiefly Internet Explorer) do not support it. In such browsers, charAt must be used to access characters of a string. It's also important to remember that you cannot use this notation to set a character of a string, only to access or examine the character.
