![](bbox=[0.26, 0.1, 0.88, 0.45])

**FIGURE 3.11**
The result is produced by exactly the same "Hi User" program.

The code for the new version of hiUser shows how to achieve this trick:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Hi User</title>
</head>
<body>
<h1>Hi User</h1>
<?php
if (filter_has_var(INPUT_POST, "userName")){

// the form exists, so work with it
$userName = filter_input(INPUT_POST, "userName");
print "<h2>Hi there, $userName!</h2>\n";
} else {
```