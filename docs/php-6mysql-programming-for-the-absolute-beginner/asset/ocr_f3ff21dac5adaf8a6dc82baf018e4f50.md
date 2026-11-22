![](bbox=[0.265, 0.105, 0.87, 0.445])

**FIGURE 3.8**
After rolling again, the program reports the binary representation of the new roll.

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Binary Dice</title>
</head>
<body>
<h1>Binary Dice</h1>
<h3>Demonstrates multiple if structure</h3>
<?php
$roll = rand(1,6);
if ($roll == 1){
$binValue = "001";
} else if ($roll == 2){
$binValue = "010";
} else if ($roll == 3){
$binValue = "011";
} else if ($roll == 4){
```