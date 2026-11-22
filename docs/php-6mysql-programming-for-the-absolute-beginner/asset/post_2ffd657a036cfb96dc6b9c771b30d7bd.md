
All the work in the ThreePlusFive program is done with two variables called $x and $y. (I know, I recommended that you assign variables longer, descriptive names, but these variables are commonly used in arithmetic problems, so these very short variable names are okay in this instance.) The code for the program looks like this:

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Three Plus Five</title>
</head>
<body>
<h1>Three Plus Five</h1>
<h3>Demonstrates use of numeric variables</h3>
<?php
$x = 3;
$y = 5;
$sum = $x + $y;
$dif = $x - $y;
$prod = $x * $y;
$quotient = $x / $y;
print <<< HERE
<p>$x + $y = $sum</p>
<p>$x - $y = $dif</p>
<p>$x * $y = $prod</p>
<p>$x / $y = $quotient</p>
HERE;
?>
</body>
</html>
```

## Assigning Numeric Values

You create a numeric variable like any other variable in PHP: Simply assign a value to a variable. Notice that numeric values do not require quotation marks. I created variables called $x and $y and assigned appropriate values to these variables.

## Using Mathematical Operators

For each calculation, I want to print the problem as well as its solution. This line prints out the values of the $x and $y variables with the plus sign between them:

```
print "$x + $y = ";
```

In this particular case (since $x is 3 and $y is 5), it prints out this literal value: 3 + 5 =

Because the plus and the equals signs are inside quotation marks, they are treated as ordinary text elements. PHP doesn't do any calculation (such as addition or assignment) with them.

The next line does not contain any quotation marks:

```
print $x + $y;
```

It calculates the value of $x + $y and prints the result (8) to the web page.

## IN THE REAL WORLD

Numbers without any decimal point are called integers and numbers with decimal values are called real numbers. Computers store these two types differently, and this distinction sometimes leads to problems. PHP does its best to shield you from this type of issue.

For example, since the values 3 and 5 are both integers, the results of the addition, subtraction, and multiplication problems are also guaranteed to be integers. However, the quotient of two integers is often a real number. Many languages would either refuse to solve this problem or give an incorrect result. They might say that 3 / 5 = 0, rather than 0.6. PHP tries to convert things to the appropriate type whenever possible, and it usually does a pretty good job.

You sometimes need to control this behavior, however. The setType() function lets you force a particular variable into a particular type. You can look up the details in the online Help for PHP (at http://www.php.net).

Most of the math symbols you are familiar with also work with numeric variables. The plus sign (+) is used for addition, the minus sign (-) indicates subtraction, the asterisk (*) multiplies, and the forward slash (/) divides. The remainder of the program illustrates how PHP does subtraction, multiplication, and division.

It's important to recognize that two different pages are involved in the transaction. In this section, you learn how to link an HTML page to a particular script and how to write a script that expects certain form information.

## CREATING A FORM TO ASK A QUESTION

It's very typical for PHP programs to be made of two or more separate documents. An ordinary HTML page contains a form, which the user fills out. When the user presses the Submit button, the information in all the form elements is sent to a program specified by a special attribute of the form. This program processes the information from the form and returns a result, which looks to the user like an ordinary web page. To illustrate, look at the whatIsName.html page in Figure 2.7

![](img/0491b556bd59d854a92ff3f00714cc3a_55_0.png)

### FIGURE 2.7

This ordinary HTML page contains a form.

The whatsName.html page does not contain any PHP at all. It’s simply an HTML page with a form on it. When the user clicks the Submit Query button, the page sends the value in the text area to a PHP program called hiUser.php. Figure 2.8 shows what happens when the hiUser.php program runs.

![](img/0491b556bd59d854a92ff3f00714cc3a_56_0.png)

It’s important to recognize that two different pages are involved in the transaction. In this section, you learn how to link an HTML page to a particular script and how to write a script that expects certain form information.

## Building an HTML Page with a Form

Forms are very useful when you want to get information from the user. To illustrate how this is done, look at the whatsName.html code:

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>What's your name?</title>
<link rel = "stylesheet"
type = "text/css"
href = "whatsName.css" />
</head>
<body>
<h1>What's your name?</h1>
<h3>Writing a form for user input</h3>
<form method = "get"
action = "hiuser.php">
<fieldset>
<label>
Please type your name:
</label>
<input type = "text"
name = "userName"
value = "" />
<input type = "submit" />
</fieldset>
</form>
</body>
</html>
```

If you're familiar with XHTML forms, there is only one element of this page that may not be familiar to you. Take a careful look at the form tag. It contains two new attributes. action is one of those attributes. The other, method, indicates how the data is sent to the browser. get and post are the two primary methods. post is the most powerful and flexible, so it is the one I use most often in this book. However, you see some interesting ways to use get later in this chapter in "Sending Data without a Form." For that reason, I show the get technique first.

If you've spent more time in HTML than XHTML, there may be some other unfamiliar elements in this code. Note that I'm using the fieldset and label tags to describe the organization of the form. This allows me to use an external CSS file to describe exactly how the page should look.
Please see my website at http://www.aharrisbooks.net for plenty of resources on how to build XHTML pages with CSS formatting.

## Setting the Action Attribute to a Script File

The other attribute of the form tag is the action attribute. It determines the URL of a program, designed to read the page and respond with another page. The URL can be an absolute reference (which begins with http:// and contains the entire domain name of the response program), or a relative reference (meaning the program is in the same directory as the original web page). When possible, I prefer relative references because they are cleaner and easier to manage.

The whatsName.html page contains a form with its action attribute set to hiuser.php. Whenever the user clicks the Submit button, the values of all the fields (only one in this case) are packed up and sent to a program called hiuser.php, which is expected to be in the same directory as the original whatsName.html page.

## Writing a Script to Retrieve the Data

The code for hiuser.php expects to be run from whatsName.html. The form that called the hiuser.php code is expected to have an element called userName. Take a look at the code for hiuser.php and see what I mean.

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Hi User</title>
</head>
<body>
<h1>Hi User</h1>
<h3>PHP program that receives a value from "whatsName"</h3>

<?php

$userName = filter_input(INPUT_GET, "userName");
print "<h3>Hi there, $userName!</h3>";

?>

</body>
</html>
```

Like many PHP pages, hiuser.php is mainly HTML. The only thing that’s different is the two new lines of code. One creates a variable called $userName, and the other uses that variable in a print statement.

The first line extracts the user name from the previous form. When the form is sent to the server, all the form data is passed to the server, which can extract the data. The filter_input() function is one way to retrieve that data.
