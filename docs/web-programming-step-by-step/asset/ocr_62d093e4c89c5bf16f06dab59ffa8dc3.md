```
<!DOCTYPE html>
<html>
<head>
<title>Include Example</title>
</head>
<body>
<?php
include("partial1.php");
?>

<p>My dad always says:</p>

<?php
include("partial2.php");
?>

<p>My name is <?= piglatin("marty") ?>/p>
</body>
</html>
```

I think that I shall never see
A poem lovely as a tree

My dad always says:

* It's better to be lucky than smart.
* No good deed goes unpunished.

My name is arty-may

# Example 5.51 Overall page that includes other files

There are some other variations on include that can be useful in different situations. There is an include_once statement that behaves identically to include, but it will only include the file once into any given page. This can be useful when several files include a common resource library of code, but you don't want to include multiple copies of it. There is also a require statement (and related require_once) that behaves identically to include, but if the file to be included is not found, require will stop the page from displaying and show a fatal error message instead. Therefore it can be safer to use require so that you'll catch errors earlier when you have missing files on your server.

Table 5.21 summarizes these statements.

| Function | Description |
|---|---|
| include(f) | pastes the contents of one file into another |
| require(f) | same as include, but shows an error if the file to include is not found |
| include_once(f), require_once(f) | same as include and require, but prevents the same file's contents from being included in a page multiple times (recommended) |

# Table 5.21 Page inclusion statements