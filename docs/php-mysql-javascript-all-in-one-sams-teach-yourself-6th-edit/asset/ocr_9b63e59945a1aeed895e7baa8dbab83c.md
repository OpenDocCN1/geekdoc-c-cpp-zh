# NOTE

I've also included the opening brace ({) on the first line of the function. This is a common style, but you can also place the brace on the next line or on a line by itself.

Next, the function needs to calculate the average of the four parameters. You can calculate this by adding them and then dividing by the number of parameters (in this case, 4). Thus, here is the next line of the function:

```
var result = (a + b + c + d) / 4;
```

This statement creates a variable called result and calculates the value assigned to result by adding the four numbers and then dividing by 4. (The parentheses are necessary to tell JavaScript to be absolutely sure to perform the addition before the division.)

To send this result back to the script that called the function, you use the return keyword. Here is the last part of the function:

```
return result;
}
```

Listing 8.3 shows the complete average function in an HTML document. This HTML document also includes a small script in the <body> section that calls the average function and displays the result.

# LISTING 8.3 The average Function in an HTML Document

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>Function Example: Average</title>
<script type="text/JavaScript">
function average(a,b,c,d) {
var result = (a + b + c + d) / 4;
return result;
}
</script>
</head>
<body>
<h1>Function Example: Average</h1>
<p>The following is the result of the function call.</p>
<script type="text/JavaScript">
var score = average(3,4,5,6);
document.write("The average is: " + score);
</script>
</body>
</html>
```