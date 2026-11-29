```
<!DOCTYPE html>
<html>
<head>
<title>My web page</title>
</head>
<body>
<?php
for ($i = 1; $i <= 100; $i++) {
?>
<p>
All work and no play makes Jack a dull boy.
</p>
<?php
}
?>
</body>
</html>
```

# Example 5.28 Common error: PHP bracket mismatches

# 5.3.2 Expression Blocks

The preceding examples have shown how to embed HTML text into PHP code. But the syntax shown previously doesn't work well when you want to insert PHP values into the middle of a block of HTML. In this section we will examine a structure called an expression block that is used in HTML mode to represent a very short switch into PHP mode to inject the value of a single PHP expression into the page. An expression block has the following syntax:

```
<?= expression ?>
```

# Example 5.29 Syntax template for expression block

The above syntax is exactly equivalent to writing: `<?php print expression; ?>` But the shorter syntax is much more pleasant to read and to write. Often the expression is just a variable, but it can be any complex expression. For example, the following code shows two expression blocks.

```
<?php
$stuff = "Everything";
?>
```

```
<p>
The answer to the ultimate question of Life, the
Universe and <?= $stuff ?> is '<?= 6 * 7 ?>'!
</p>
```

The answer to the ultimate question of Life, the Universe and Everything is '42'

# Example 5.30 Expression blocks

Notice that the apostrophes and exclamation point around the number 42 are placed flush against the outside of the <?= and ?> tags to make sure that they appear next to the value 42 in the resulting HTML output.

If our example from the previous section were changed to print 100 squared numbers instead of 100 quotes about being a dull boy, its code could be written with the blocks shown in Example 5.31.