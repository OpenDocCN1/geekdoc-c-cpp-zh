
The key idea here is that the program runs more than once. When the user first links to hiUser.php, the program creates a form. The user enters a value on the form, and presses the Submit button. This causes exactly the same program to be run again on the server. This time, though, the $userName variable is not empty, so rather than generating a form, the program uses the variable's value in a greeting.

Server-side programming frequently works in this way. It isn't uncommon for a user to call the same program many times in succession as part of solving a particular problem. You often use branching structures such as the if and switch statements to direct the program flow based on the user's current state of activity.

If you're using a very old version of PHP (prior to 5.2), you may not have access to filter_has_var(). In this case, extract the value from the form using $_REQUEST, and then use the empty() function to determine if that variable has a value. See Chapter 5 for more on using the $_REQUEST technique.

## Responding to Checkboxes

Now that you know how to use the if structure and the filter_has_var() function, you can work with checkboxes. Take a look at the following HTML code:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Checkbox Demo</title>
<link rel = "stylesheet"
type = "text/css"
href = "checkDemo.css" />
</head>
<body>
<h1>Checkbox Demo</h1>
<h2>Demonstrates checkboxes</h2>
<form action = "checkDemo.php"
method = "post">
<fieldset>
<legend>What would you like with that?</legend>
<input type = "checkbox"
name = "chkFries"
value = "1.00" /><label>Fries</label>
<input type = "checkbox"
name = "chkSoda"
value = ".85" /><label>Soda</label>
<input type = "checkbox"
name = "chkShake"
value = "1.30" /><label>Shake</label>
<input type = "checkbox"
name = "chkKetchup"
value = ".05" /><label>Ketchup</label>

<button type = "submit">
place order
</button>
</fieldset>
</form>

</body>
</html>
```

This code generates the printout shown in Figure 3.12.

![](img/0491b556bd59d854a92ff3f00714cc3a_100_0.png)

FIGURE 3.12
This page has a series of checkboxes.

When the user submits this form, it calls checkDemo.php, which looks like Figure 3.13.

![](img/0491b556bd59d854a92ff3f00714cc3a_101_0.png)

Checkboxes are a little different from other form elements, which consistently return a name/value pair. Checkboxes also have a name and a value, but the checkbox variable is sent to the server only if the box has been checked. As an example, compare Figures 3.12 and 3.13. You can see that only two of the checkboxes were selected. These checkboxes report values. If a checkbox isn't selected, its name and value are not reported to the program.

Take a look at the code for the checkDemo.php program to see how this works:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>checkDemo.php</title>
</head>
<body>
<?php
$total = 0;
if (filter_has_var(INPUT_POST, "chkFries")){
print "<p>You wanted fries</p> \n";
$total += filter_input(INPUT_POST, "chkFries");
}

if (filter_has_var(INPUT_POST, "chkSoda")){
print "<p>You wanted a soda</p> \n";
$total += filter_input(INPUT_POST, "chkSoda");
}

if (filter_has_var(INPUT_POST, "chkShake")){
print "<p>You wanted a shake</p> \n";
$total += filter_input(INPUT_POST, "chkShake");
}

if (filter_has_var(INPUT_POST, "chkKetchup")){
print "<p>You wanted ketchup</p> \n";
$total += filter_input(INPUT_POST, "chkKetchup");
}

print "<p>The total cost is: \${$total}</p> \n";
?>
</body>
</html>
```

![](img/0491b556bd59d854a92ff3f00714cc3a_102_0.png)

Checkboxes are a little different from other form elements. If you try to read the value of the checkbox with filter_input() and the checkbox wasn't checked, you'll get an error. If a form has checkboxes, you must first check for the presence of the variable, then work with it if it exists.

The first part of the program simply prints out the expected variables. As you can see, if the checkbox was not been selected, the associated variable is never created. You can use the filter_has_var() function to determine if a checkbox has been checked. I tallied the values associated with all the selected checkboxes to get a grand total.

## USING FUNCTIONS TO ENCAPSULATE PARTS OF THE PROGRAM

It hasn't taken long for your programs to get complex. As soon as the code gets a little bit larger than a screen in your editor, it gets much harder to track. Programmers like to break up code into smaller segments called functions to help keep everything straight. A function is like a miniature program. It is designed to do one job well. Look at Figure 3.14 for an example.

### Examining the This Old Man Program

Song lyrics often have a very repetitive nature. The "This Old Man" song shown in Figure 3.14 is a good example. Each verse is different, but the chorus is always the same. You write each verse when you write the lyrics to such a song, but only write the chorus once. After that, you simply write "chorus." This works very much like functions in programming language. The code for the This Old Man program illustrates:

![](img/0491b556bd59d854a92ff3f00714cc3a_103_0.png)

FIGURE 3.14 This song has a straightforward pattern: verse, chorus, verse, chorus.

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>This Old Man</title>
</head>
<body>
<h1>This Old Man</h1>
<h3>Demonstrates use of functions</h3>
<?php
verse1();
chorus();
verse2();
chorus();

function verse1(){
print <<<HERE
<p>
This old man, he played 1<br />
He played knick-knack on my thumb
</p>
HERE;
} // end verse1
}

function verse2(){
print <<<HERE
<p>
This old man, he played 2<br />
He played knick-knack on my shoe
</p>
HERE;
} // end verse2
}

function chorus(){
print <<<HERE
<p>
...with a knick-knack<br />
paddy-whack<br />
give a dog a bone<br />
this old man came rolling home<br />
</p>
HERE;
} // end chorus
}

?>
</body>
</html>
```

Careful examination of this code shows how it works. The main part of the program is extremely simple:

```
verse1();
chorus();
verse2();
chorus();
```

## Creating New Functions

The This Old Man code appears to have some new PHP functions. I called the verse1() function, then the chorus() function, and so on. These new functions weren't shipped with PHP. Instead, I made them as part of the page. You can take a set of instructions and store them with a name. This essentially builds a new temporary command in PHP, so you can combine simple commands to do complex things.

Building a function is simple. Use the keyword function followed by the function's name and a set of parentheses. Keep the parentheses empty for now; you learn how to use this feature in the next section. Use a pair of braces ({}) to combine a series of code lines into one function. Don't forget the right brace (}) to end the function definition. It's smart to indent everything between the beginning and end of a function.

![](img/0491b556bd59d854a92ff3f00714cc3a_105_0.png)

When you look at my code, you note there's one line I never indent: the HERE token used for multi-line strings. The word HERE acts like a closing quotation mark and must be all the way to the left side of the screen, so it can't be indented.

![](img/0491b556bd59d854a92ff3f00714cc3a_105_1.png)

You can use any function name you like (as long as you avoid spaces and punctuation). Careful, though: If you try to define a function that already exists, you're bound to get confused. PHP has a large number of functions already built in. If you're having strange problems with a function, look at the online help to see if that function already exists.

The chorus() function is especially handy in this program because it can be reused. It isn't necessary to rewrite the code for the chorus each time, when you can simply call a function instead.

## USING PARAMETERS AND FUNCTION VALUES

Functions are meant to be self-contained. This is good because the entire program can be too complex to understand. If you break the complex program into smaller functions, each function can be set up to work independently. When you work inside a function, you don't have
