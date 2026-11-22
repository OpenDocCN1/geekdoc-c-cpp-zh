Once again, the basic structure is just like the basic for loop program, but changing the for structure parameters alters the program's behavior. The code for this program shows how it is done:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>
Counting Backwards
</title>
</head>
<body>
<h1>Counting Backwards</h1>
<?php
print "<p> \n";
for ($i = 10; $i > 0; $i--){
print "$1 <br />\n";
} // end for loop
print "</p> \n";
?>
</body>
</html>
```

If you understand how for loops work, the changes all make sense. I'm counting backwards this time, so $1 begins with a large value (in this case 10). The condition for continuing the loop is now $1 > 0, which means the loop continues as long as $1 is greater than 0. The loop ends as soon as $1 is 0 or less.

Note that rather than adding a value to $1, this time I decrement by 1 each time through the loop. If you're counting backwards, be very careful that the sentry variable has a mechanism for getting smaller. Otherwise, the loop never ends. Recall that $1++ adds 1 to $1; $1-- subtracts 1 from $1.