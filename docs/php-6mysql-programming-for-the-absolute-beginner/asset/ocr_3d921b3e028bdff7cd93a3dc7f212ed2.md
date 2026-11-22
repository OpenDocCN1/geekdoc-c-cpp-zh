```
```
</head>
<body>
<h1>A simple for loop</h1>
<div>
<?php
for ($i = 0; $i < 10; $i++){
print "$i <br />\n";
} // end for loop
?>
</div>
</body>
</html>
```
```

Each number is printed in the line that looks like this:

```
```
print "$i <br />\n";
```
```

This line can print only one value, but it happens 10 times. The key to this behavior is the for statement. The for structure has three main parts: a variable declaration, a condition, and an increment statement.

> > The \n character signifies a newline or carriage return. This means that the program's HTML source code places each number on a separate line. The <br /> tag ensures that the HTML output also places each number on its own line. While carriage returns in the HTML source don't have much to do with how the output looks, I like my programs' code to be written as carefully as the stuff I build by hand.

# ## Initializing a Sentry Variable

For loops usually involve an integer (non-decimal) variable. Sometimes the key variable in a loop is referred to as a sentry variable, because it acts like a gatekeeper to the loop. The first part of a for loop definition is a line of code that identifies and initializes the sentry variable to some starting value. In the simple for loop demo, the initialization segment looks like this:

```
```
$i = 0;
```
```