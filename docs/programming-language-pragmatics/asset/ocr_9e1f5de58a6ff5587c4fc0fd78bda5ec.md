```
<!DOCTYPE html>
<html lang="en">
<head><meta charset="utf-8"><title>Adder</title></head>
<body><p>
<?php
$argA = $_REQUEST['argA']; $argB = $_REQUEST['argB'];
$sum = $argA + $argB;
echo "$argA plus $argB is $sum\n";
?>
</p></body></html>
```

```
<!DOCTYPE html>
<html lang="en">
<head><meta charset="utf-8">
<?php
$argA = $_REQUEST['argA']; $argB = $_REQUEST['argB'];
if ($argA == "" || $argB == "") {
?>
<title>Adder</title></head><body>
<form action="adder.php" method="post">
<p>Input name="argA" size="3"> First addend<br>
<input name="argB" size="3"> Second addend</p>
<p><input type="submit"/></p>
</form></body></html>
<?php } else {
?>
<title>Sum</title></head><body><p>
<?php
$sum = $argA + $argB;
echo "$argA plus $argB is $sum\n";
?>
</p></body></html>
<?php } ?>
```

Figure 14.14 An interactive PHP web page. The script at top could be used in place of the script in the middle of Figure 14.11. The lower script in the current figure replaces both the web page at the top and the script in the middle of Figure 14.11. It checks to see if it has received a full set of arguments. If it hasn’t, it displays the fill-in form; if it has, it displays results.