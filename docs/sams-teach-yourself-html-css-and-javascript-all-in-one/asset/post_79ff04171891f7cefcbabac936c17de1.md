
```
LISTING 17.1 Continued
<title>Functions</title>
<script type="text/javascript">
function Greet(who) {
    alert("Greetings, " + who);
}
</script>
</head>
<body>
<p>This is the body of the page.</p>
</body>
</html>
```

## Calling the Function

You have now defined a function and placed it in an HTML document. However, if you load Listing 17.1 into a browser, you'll notice that it does absolutely nothing. This is because the function is defined—ready to be used—but we haven't used it yet.

Making use of a function is referred to as calling the function. To call a function, use the function's name as a statement in a script. You will need to include the parentheses and the values for the function's parameters. For example, here's a statement that calls the Greet function:

```
Greet('Fred');
```

This tells the JavaScript interpreter to transfer control to the first statement in the Greet function. It also passes the parameter "Fred" to the function. This value will be assigned to the who variable inside the function.

## LISTING 17.2 The Complete Function Example

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Functions</title>
<script type="text/javascript">
function Greet(who) {
```

> TIP
> Functions can have more than one parameter. To define a function with multiple parameters, list a variable name for each parameter, separated by commas. To call the function, specify values for each parameter separated by commas.

## LISTING 17.2 Continued

```
alert("Greetings, " + who);
}
</script>
</head>
<body>
<h1>Function Example</h1>
<script type="text/javascript">
//Prepare to be greeted twice.
Greet("Fred");
Greet("Ethel");
</script>
</body>
</html>
```

This listing includes a second set of <script> tags in the body of the page. The second script includes two function calls to the Greet function, each with a different name.

Now that you have a script that actually does something, try loading it into a browser. You should see something like Figure 17.1, which shows the Greeting script when it is initially loaded in a browser.

FIGURE 17.1 The output of the Greeting example.

![](img/dc3540d1870e97001a88e6a215b15714_358_0.png)

> NOTE Notice that the second alert message isn't displayed until you press the OK button on the first alert. This is because JavaScript processing is halted while alerts are displayed.

## Returning a Value

The function you just created displays a message to the user, but functions can also return a value to the script that called them. This enables you to use functions to calculate values. As an example, you can create a function that averages four numbers.

Your function should begin with the function keyword, the function's name, and the parameters it accepts. We will use the variable names a, b, c, and d for the four numbers to average. Here is the first line of the function:

```
function Average(a,b,c,d) {
```

Next, the function needs to calculate the average of the four parameters. You can calculate this by adding them, and then dividing by the number of parameters (in this case, 4). Thus, here is the next line of the function:

```
result = (a + b + c + d) / 4;
```

This statement creates a variable called result and calculates the result by adding the four numbers, and then dividing by 4. (The parentheses are necessary to tell JavaScript to perform the addition before the division.)

To send this result back to the script that called the function, you use the return keyword. Here is the last part of the function:

```
return result;
```

```
}
```

## LISTING 17.3 The Average Function in an HTML Document

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Function Example: Average</title>
<script type="text/javascript">
function Average(a,b,c,d) {
result = (a + b + c + d) / 4;
return result;
}
</script>
</head>
```

> NOTE
> I've included the opening brace ({) on the first line of the function. This is a common style, but you can also place the brace on the next line or on a line by itself.

## LISTING 17.3 Continued

```
<body>
<h1>Function Example: Average</h1>
<p>The following is the result of the function call.</p>
<script type="text/javascript">
score = Average(3,4,5,6);
document.write('The average is: ' + score);
</script>
</body>
</html>
```

> TIP
> You can also use the function call directly in an expression. For example, you could use the alert statement to display the result of the function alert(Average(1,2,3,4))

You can use a variable with the function call, as shown in this listing. This statement averages the numbers 3, 4, 5, and 6 and stores the result in a variable called score:
score = Average(3,4,5,6);

## Introducing Objects

In the previous chapter, you learned how to use variables to represent different kinds of data in JavaScript. JavaScript also supports objects, a more complex kind of variable that can store multiple data items and functions.

Although a variable can have only one value at a time, an object can contain multiple values, as well as functions for working with the values. This enables you to group related data items and the functions that deal with them into a single object.

In this chapter, you'll learn how to define and use your own objects. You've already worked with some of them, including

- DOM objects—Allow your scripts to interact with web pages. You learned about these in Chapter 15, “Working with the Document Object Model (DOM).”
- Built-in objects—Include strings and arrays, which you learned about in Chapter 16, “Using JavaScript Variables, Strings, and Arrays.”

The syntax for working with all three types of objects—DOM objects, built-in objects, and custom objects—is the same, so even if you don’t end up creating your own objects, you should have a good understanding of JavaScript’s object terminology and syntax.

## Creating Objects

When you created an array in the previous chapter, you used the following JavaScript statement:

```
scores = new Array(4);
```

The new keyword tells the JavaScript interpreter to use a function—in this case, the built-in Array function—to create an object. You'll create a function for a custom object later in this chapter.

## Object Properties and Values

Each object has one or more properties—essentially, variables that will be stored within the object. For example, in Chapter 15, you learned that the location.href property gives you the URL of the current document. The href property is one of the properties of the Location object in the DOM.

You've also used the length property of String objects, as in the following example from the previous chapter:

```
test = "This is a test.";
document.write(test.length);
```

Like variables, each object property has a value. To read a property's value, you simply include the object name and property name, separated by a period, in any expression, as in test.length previously. You can change a property's value using the = operator, just like a variable. The following example sends the browser to a new URL by changing the location.href property:

```
location.href="http://www.google.com/";
```

> NOTE
> An object can also be a property of another object. This is referred to as a child object.

## Understanding Methods

Along with properties, each object can have one or more methods. These are functions that work with the object's data. For example, the following JavaScript statement reloads the current document, as you learned in Chapter 15:

```
location.reload();
```

When you use reload(), you're using a method of the location object. Like normal functions, methods can accept arguments in parentheses and can return values.
