by defining an expression, and then defines a series of branches based on the value of that expression.

# Building the Switch Dice Program

The Switch Dice program code looks different from the Binary Dice code, but the results are essentially the same—except this program speaks Latin rather than Geek (sorry for the terrible pun):

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Switch Dice</title>
</head>
<body>
<h1>SwitchDice</h1>
<h3>Demonstrates switch structure</h3>
<?php
$roll = rand(1,6);
switch ($roll)){
case 1:
$fromValue = "I";
break;
case 2:
$fromValue = "II";
break;
case 3:
$fromValue = "III";
break;
case 4:
$fromValue = "IV";
break;
case 5:
$fromValue = "V";
break;
case 6:
```