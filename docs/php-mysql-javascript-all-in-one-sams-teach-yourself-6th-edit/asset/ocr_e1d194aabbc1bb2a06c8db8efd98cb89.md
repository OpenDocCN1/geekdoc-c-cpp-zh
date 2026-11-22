# CAUTION

Function names are case sensitive. If you define a function such as `greet` with a lowercase letter, be sure you use the identical name when you call the function. That is to say, if you define the function with the name `greet` but you attempt to call the function using `Greet`, it will not work.

Now, about those parentheses. The `greet` function shown earlier always does the same thing: Each time you use it, it displays the same message in the alert pop-up window.

To make this (or any) function more flexible, you can add `parameters`. These are variables that are received by the function each time it is called. For example, you can add a parameter called `who` that tells the function the name of the person to greet, based on the value of that parameter, called the argument, when the function is called. Here is the modified `greet` function:

```
function greet(who) {
  alert("Greetings, " + who + "!");
}
```

To call this function and see its behavior in action, you need to include it in an HTML document. Traditionally, the best place for a function definition is within the `<head>` section of the document. Because the statements in the `<head>` section are executed first, this ensures that the function is defined before it is used.

Listing 8.1 shows the `greet` function embedded in the header section of an HTML document, but not yet called into action.

# LISTING 8.1 The greet Function in an HTML Document

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>Functions</title>
<script type="text/javascript">
function greet(who) {
  alert("Greetings, " + who + "!");
}
</script>
</head>
<body>
<p>This is the body of the page.</p>
</body>
</html>
```