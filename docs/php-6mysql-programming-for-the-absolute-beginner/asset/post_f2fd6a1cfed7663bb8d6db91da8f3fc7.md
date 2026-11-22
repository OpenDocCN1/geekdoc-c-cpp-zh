
## Using foreach with Associative Arrays

The foreach loop is just as useful with associative arrays as it is with vanilla arrays. However, it uses a slightly different syntax. Take a look at this code from the assoc.php page:

```
foreach ($worldCap as $country => $capital){
 print "$country: $capital<br>\n"; // end foreach
```

A foreach loop for a regular array uses only one variable because the index can be easily calculated. In an associative array, each element in the array has a unique index and value. The associative form of the foreach loop takes this into account by indicating two variables. The first variable holds the index. The second variable refers to the value associated with that index. Inside the loop, you can refer to the current index ($country) and value ($capital) using whatever variable names you designated in the foreach structure.

Each time through the loop, you are given a name/value pair. In this example, the name is stored in the variable $country, because all the indices in this array are names of countries. Each time through the loop, $country has a different value. In each iteration, the value of the $capital variable contains the array value corresponding to the current value of $country.

> Unlike traditional arrays, you cannot rely on associative arrays to return in any particular order when you use a foreach loop to access array elements. If you need elements to show up in a particular order, call them explicitly.

## Using Built-In Associative Arrays

Associative arrays are extremely handy because they reflect a kind of information storage very frequently used. In fact, you’ve been using associative arrays in disguise ever since Chapter 2, “Using Variables and Input.” Whenever your PHP program receives data from a form, that data is actually stored in a number of associative arrays for you. The filter_input() function you’ve been using to extract information from web forms actually is extracting data from one of a number of associative arrays.

When you worked with session variables in Chapter 4, you were also working with an associative array.

Even when you use automated tools like filter_input(), it’s useful to know how to use the built-in arrays because:

- Use of filter_input isn’t yet widespread; you’ll see lots of existing code that uses the associative array technique instead.
- As of PHP6, you can’t use filter_input() for everything; for some types of input (like session variables) you still need to use associative arrays.
- Occasionally you'll find the built-in arrays easier to work with than the filter_input() technique.

## Introducing the formReader.php Program

The formReader.php program is actually one of the first PHP programs I ever wrote, and it's one I use frequently. It's very handy, because it can take the input from any HTML form and report the names and values of each of the form elements on the page. To illustrate, Figure 5.6 shows a typical web page with a form. (This one is called sampleForm.html), but the formReader program works with any form.

When the user clicks the Submit Query button, formReader responds with some basic diagnostics, as you can see from Figure 5.7.

## Reading the $_REQUEST Array

All the fields sent to your program are automatically stored in a special associative array called $_REQUEST. Each field name on the original form becomes a key, and the value of that field becomes the value associated with that key. If you have a form with a field called userName, you can get the value of the field by calling $_REQUEST["userName"].

![](img/0491b556bd59d854a92ff3f00714cc3a_181_0.png)

FIGURE 5.6 This form, which has three basic fields, calls the formReader.php program.

![](img/0491b556bd59d854a92ff3f00714cc3a_182_0.png)

FIGURE 5.7 The formReader.php program determines each field and its value.

The $_REQUEST array is also useful because you can use a foreach loop to quickly determine the names and values of all form elements known to the program. The formReader.php program source code illustrates how this is done:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Form Reader</title>
</head>
<body>
<h1>Form Reader</h1>
<h3>Here are the fields I found on the form</h3>
<?php
print <<<HERE
<table border="1">
<tr>
<th>Field</th>
<th>Value</th>
</tr>
HERE;
foreach ($_REQUEST as $field => $value){
print <<<HERE
<tr>
<td>$field</td>
<td>$value</td>
</tr>
HERE;
} // end foreach
print "</table>\n";
?>
```

Note how I stepped through the $_REQUEST array. Each time through the foreach loop, the current field name is stored in the $field variable and the value of that field is stored in $value.

![](img/0491b556bd59d854a92ff3f00714cc3a_183_0.png)

I use this script when I'm debugging my programs. If I'm not getting the form elements I expected from a form, I put a foreach $_REQUEST loop in at the top of my program to make sure I know exactly what's being sent to the program. Often this type of procedure can help you find misspellings or other bugs.

PHP supplies a number of other extremely useful associative arrays. If you want to see a list of all the variables sent through the get mechanism, you can use $_GET. The $_POST array contains only those variables sent through a post request. The $_SESSION array contains all the session variables. In fact, the $_REQUEST array is simply the union of $_POST, $_GET, $_SESSION, and $_COOKIE.

![](img/0491b556bd59d854a92ff3f00714cc3a_183_1.png)

It's possible that you'll see another variable shown on your form. If you've been experimenting with session variables, a sessionID variable may appear with a strange value. This is used to help the browser keep track of session variables. You can use the web developer toolbar (in Firefox) to clear session variables, or ignore them, as they will be automatically deleted when you close the browser.

There are a few other special variables you might investigate in the PHP documentation for special situations.

The $_SERVER variable contains information about the web server (especially $_SERVER['REMOTE_ADDR']) that can be used to determine the IP address of the user. Finally, the $_FILES array contains a link to any files uploaded onto the server.

These variables are called superglobals because they are automatically set as global variables and can be used anywhere in the program (even in functions) without any special global declaration.

## IN THE REAL WORLD

The superglobals seem pretty great, and they are very popular tools. In fact, right now it is more common to use $_REQUEST to extract data from a form than to use the filter_input() technique described in the book. I recommend filter_input() because it uses the superglobals, but adds a layer of filtering to them. The default behavior of filter_input() makes the variables much more secure than they would be using straight $_REQUEST, and it gives you the ability to filter with much more detail, specifying that a particular input should only yield integer data, or should be pre-filtered to be an appropriate format for an e-mail address. See the extensive documentation for filter_input() on the PHP documentation site.

## CREATING A MULTIDIMENSIONAL ARRAY

Arrays are very useful structures for storing various kinds of data into the computer's memory. Normal arrays are much like lists. Associative arrays are like name/value pairs. A third special type, a multidimensional array, acts much like table data. For instance, imagine you were trying to write a program to help users determine the distance between major cities. You might start on paper with a table like Table 5.1.

| | Indianapolis | New York | Tokyo | London |
|---|---|---|---|---|
| Indianapolis | 0 | 648 | 6476 | 4000 |
| New York | 648 | 0 | 6760 | 3470 |
| Tokyo | 6476 | 6760 | 0 | 5956 |
| London | 4000 | 3470 | 5956 | 0 |
