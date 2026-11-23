
```
document.body.appendChild(console);

}
console.innerHTML += "<p>" + message + "</p>";

}
```

In this new version of log(), the code first checks to see if the debugging element already exists. If not, then a new <div> element is created and assigned stylistic information to separate it from the rest of the page. After that, the message is written into the <div> using innerHTML. The result is a small area that displays log information on the page. This approach may be useful when debugging code in Internet Explorer 7 and earlier or other browsers that don't support a JavaScript console.

> As with console logging, page-logging code should be removed before the code is used in a production environment.

## Throwing Errors

As mentioned earlier, throwing errors is an excellent way to debug code. If your error messages are specific enough, just seeing the error as it's reported may be enough to determine the error's source. The key to good error messages is for them to provide exact details about the cause of the error so that additional debugging is minimal. Consider the following function:

```
function divide(num1, num2){
    return num1 / num2;
}
```

This simple function divides two numbers but will return NaN if either of the two arguments isn't a number. Simple calculations often cause problems in web applications when they return NaN unexpectedly. In this case, you can check that the type of each argument is a number before attempting the calculation. Consider the following example:

```
function divide(num1, num2){
    if (typeof num1 !== "number" || typeof num2 !== "number"){
        throw new Error("divide(): Both arguments must be numbers.");
    }
    return num1 / num2;
}
```

Here, an error is thrown if either of the two arguments isn't a number. The error message provides the name of the function and the exact cause of the error. When the browser reports this error message, it immediately gives you a place to start looking for problems and a basic summary of the issue. This is much easier than dealing with a nonspecific browser error message.

In large applications, custom errors are typically thrown using an `assert()` function. Such a function takes a condition that should be true and throws an error if the condition is false. The following is a very basic `assert()` function:

![](img/aa3758c8bb399783ef1ddf650540c2c3_676_0.png)

```
function assert(condition, message) {
  if (!condition())
    throw new Error(message);
}
```

The `assert()` function can be used in place of multiple `if` statements in a function and can be a good location for error logging. This function can be used as follows:

```
function divide(num1, num2){
  assert(typeof num1 == "number" && typeof num2 == "number",
    "Divide(): Both arguments must be numbers.");
  return num1 / num2;
}
```

Using an `assert()` function reduces the amount of code necessary to throw custom errors and makes the code more readable compared to the previous example.

## COMMON INTERNET EXPLORER ERRORS

Internet Explorer has traditionally been one of the most difficult browsers in which to debug JavaScript errors. The browser's error messages are generally short and confusing, with little or no context given. As Internet Explorer is the most popular web browser, its errors tend to get the most attention. The following sections provide a list of common and difficult-to-debug JavaScript errors that may occur.

## Operation Aborted

Internet Explorer versions prior to 8 had perhaps one of the most confounding, annoying, and difficult-to-debug errors of all browsers: the operation aborted error. The operation aborted error occurs when part of the page that isn't yet fully loaded is being modified. The result is a modal dialog that says "Operation aborted." When the OK button is clicked, the entire web page is unloaded and replaced with a blank screen, making it very difficult to debug. The following example page causes an operation aborted error:

```
<!DOCTYPE html>
<html>
<head>
<title>Operation Aborted Example</title>
</head>
<body>
<p>The following code should cause an Operation Aborted error in IE versions
prior to 8.</p>
<div>
<script type="text/javascript">
document.body.appendChild(document.createElement('div'));
</script>
</div>
</body>
</html>
```

The problems in this example are that the JavaScript code is attempting to modify `document.body` before it is fully loaded and the `<script>` element is not a direct child of the `<body>` element. To be more specific, this error will occur whenever a `<script>` node is contained within an element and the JavaScript code attempts to modify that element's parent or ancestors using `appendChild()`, `innerHTML`, or any other DOM method that assumes the element is fully loaded.

You can work around this problem either by waiting until the element is fully loaded before trying to manipulate it or by using a different manipulation method. For example, it's quite common to add overlays to `document.body` that will appear absolutely positioned on the page. These extra elements are typically added by using `appendChild()` but could easily be changed to use `insertBefore()`. The previous example could be rewritten to avoid an operation aborted error by changing just one line, as shown here:

![](img/aa3758c8bb399783ef1ddf650540c2c3_677_0.png)

```
<!DOCTYPE html>
<html>
<head>
<title>Operation Aborted Example</title>
</head>
<body>
<p>The following code should not cause an Operation Aborted error in IE
versions prior to 8.</p>
<div>
<script type="text/javascript">
document.body.insertBefore(document.createElement('div'),
document.body.firstChild);
</script>
</div>
</body>
</html>
```

In this example, the new `<div>` element is added to the beginning of `document.body` instead of at the end. This won't cause an error, because all of the information needed to complete the operation is available when the script runs.

Another option is to move the `<script>` element so that it is a direct child of `<body>`. Consider the following example:

![](img/aa3758c8bb399783ef1ddf650540c2c3_678_0.png)

```
<!DOCTYPE html>
<html>
<head>
<title>Operation Aborted Example</title>
</head>
<body>
<!--The following code should not cause an Operation Aborted error in IE
versions prior to 8.</p>-->
</div>
<script type="text/javascript">
    document.body.appendChild(document.createElement("div"));
</script>
</body>
</html>
```

OperationAbortedExample03.htm

Here, the operation aborted error doesn't occur because the script is modifying its immediate parent instead of an ancestor.

Internet Explorer 8 and later no longer throw operation aborted errors and instead throw a regular JavaScript error with the following message:

> HTML Parsing Error: Unable to modify the parent container element before the child element is closed (KB927917).

The solution to the problem is the same even though the browser's reaction is different.

## Invalid Character

The syntax of a JavaScript file must be made up of certain characters. When an invalid character is detected in a JavaScript file, IE throws the “invalid character” error. An invalid character is any character not defined as part of JavaScript syntax. For example, there is a character that looks like a minus sign but is represented by the Unicode value 8211 (\u2013). This character cannot be used in place of a regular minus sign (ASCII code of 45) because it’s not part of JavaScript syntax. This special character is often automatically inserted into Microsoft Word documents, so you will get an illegal character error if you were to copy code written in Word to a text editor and then run it in Internet Explorer. Other browsers react similarly. Firefox throws an “illegal character” error, Safari reports a syntax error, and Opera reports a ReferenceError, because it interprets the character as an undefined identifier.

## Member Not Found

As mentioned previously, all DOM objects in Internet Explorer are implemented as COM objects rather than in native JavaScript. This can result in some very strange behavior when it comes to
