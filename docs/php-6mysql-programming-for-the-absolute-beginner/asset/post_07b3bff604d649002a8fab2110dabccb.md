
## Building the borderMaker.html Page

The borderMaker.html page contains a very typical form with most of the major input elements in it. The code for this form follows:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Border Maker</title>
<style type = "text/css">
h1, h2, h3 {
    text-align:center;
}
textarea, button {
    display: block;
    margin-left: auto;
    margin-right: auto;
    margin-bottom: 1em;
}
table {
    margin-left: auto;
    margin-right: auto
}
</style>
</head>
<body>
<h1>Border Maker</h1>
<h3>Demonstrates how to read HTML form elements</h3>
<form method = "post"
    action = "borderMaker.php">
<div id = "input">
<h3>Text to modify</h3>
<textarea name = "basicText"
rows = "10"
cols = "40">
Four score and seven years ago our fathers brought forth on this
continent a new nation, conceived in liberty and dedicated to the
proposition that all men are created equal. Now we are engaged in a
great civil war, testing whether that nation or any nation so
conceived and so dedicated can long endure.
</textarea>
</div>
<table border = "2">
<tr>
<td><h3>Border style</h3></td>
<td colspan = "2"><h3>Border Size</h3></td>
</tr>
<tr>
<td>
<select name = "borderStyle">
<option value = "ridge">ridge</option>
<option value = "groove">groove</option>
<option value = "double">double</option>
<option value = "inset">inset</option>
<option value = "outset">outset</option>
</select>
</td>
</tr>
<tr>
<td>
<select size = "5"
name = "borderSize">
<option value = "1">1</option>
<option value = "2">2</option>
<option value = "3">3</option>
<option value = "5">5</option>
<option value = "10">10</option>
</select>
</td>
</tr>
<tr>
<td>
<input type = "radio"
name = "sizeType"
value = "px"
checked = "checked" />pixels<br />
<input type = "radio"
name = "sizeType"
value = "pt" />points<br />
<input type = "radio"
name = "sizeType"
value = "cm" />centimeters<br />
<input type = "radio"
name = "sizeType"
value = "in" />inches<br />
</td>
</tr>
</table>
<div>
<button type = "submit">
show me
</button>
</div>
</form>
</body>
</html>
```

The borderMaker.html page is designed to interact with a PHP program called borderMaker.php, as you can see by inspection of the action attribute. Note that I added a value attribute for each option element, and the radio buttons all have the same name but different values. The value attribute becomes very important when your program is destined to be read by a program. Finally, the Submit button is critical, because nothing interesting happens until the user submits the form.

![](img/0491b556bd59d854a92ff3f00714cc3a_67_0.png)

I didn't include checkboxes in this particular example. I show you how checkboxes work in Chapter 3, "Controlling Your Code with Conditions and Functions," because you need conditional statements to work with them. Conditional statements allow your programs to make choices.

## Reading the Form Elements

The borderMaker.php program expects input from borderMaker.html. When the user submits the HTML form, the PHP program produces results like those shown in Figure 2.14.

In general, it doesn't matter what type of element you use on an HTML form. The PHP interpreter simply looks at each element's name and value. By the time the information gets to the server, it doesn't matter what type of input element was used. PHP automatically creates a variable corresponding to each form element. The value of that variable is the value of the element. The code used in borderMaker.php illustrates:

![](img/0491b556bd59d854a92ff3f00714cc3a_68_0.png)

Figure 2.14 The borderMaker.php code reacts to all the various input elements on the form.

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Your Output</title>
</head>
<body>
<h1>Your Output</h1>
<div style = "text-align: center">
<?php
//retrieve all the variables
$basicText = filter_input(INPUT_POST, "basicText");
$borderSize = filter_input(INPUT_POST, "borderSize");
$sizeType = filter_input(INPUT_POST, "sizeType");
$borderStyle = filter_input(INPUT_POST, "borderStyle");

$theStyle = <<<HERE
"border-width:borderSize$sizeType;
border-style:borderStyle;
border-color:green"
HERE;

print "<div style = $theStyle>";
print $basicText;
print "</div>";

?>
</div>
</body>
</html>
```

In the case of text boxes and text areas, the user types in the value directly. In borderMaker.html, there is a text area called basicText. The PHP interpreter creates a variable called $basicText. Anything typed into that text box (as a default, the first few lines of the Gettysburg Address) becomes the value of the $basicText variable.

TIP Note that if you run this program on its own (without running the HTML page first) you’ll get a blank screen and probably some HTML errors, because the PHP program is expecting to find variables that aren’t there. PHP programs are usually run directly from HTML programs. I show a great trick for eliminating this problem in Chapter 3, where you learn to build PHP programs that create their own forms when they need them.

## Reading Select Elements

Recall that both drop-down lists and list boxes are created with the select object. That object has a name attribute. Each of the possible choices in the list box is an option object. Each option object has a value attribute.

The name of the select object becomes the variable name. For example, borderMaker.html has two select objects: borderSize and borderStyle. The PHP program must retrieve two corresponding variables: $borderSize and $borderStyle. Because the user has nowhere to type a value into a select object, the values it can return must be encoded into the structure of the form itself. The value of whichever option the user selected is sent to the PHP program as the value of the corresponding variable. For example, if the user chose groove as the border style, the $borderStyle variable has the value “groove” in it.

## IN THE REAL WORLD

The options value doesn’t necessarily have to be what the user sees on the form. This “hidden value” is handy if you want to show the user one thing but send something else to the server. For example, you might want to let the user choose from several colors. In this case, you might want to create a list box that shows the user several color names, but the value property corresponding to each of the option objects might have the actual hexadecimal values. Similar tricks are used in online shopping environments, where you might let the user choose an item by its name, but the value associated with that item might be its catalog number, which is easier to work with in a database environment.

You can have multiple selections enabled in a list box. In that case, the variable contains a list of responses. While managing this list is not difficult, it is a topic for another chapter (Chapter 4, “Loops and Arrays,” to be specific). For now, concentrate on the singular list box style.

## Reading Radio Groups

CSS allows the developer to indicate sizes with a variety of measurements. This is an ideal place for a group of radio buttons because only one unit of measure is appropriate at a time. Even though there are four different radio buttons on the borderMaker.html page with the name sizeType, the PHP program will only extract one $sizeType variable. The value associated with whichever option is selected will become the value of the $sizeType variable. Note that like option elements, it is possible for the value of a radio button to be different than the text displayed beside it. Also keep in mind that it’s best to set the checked property of one radio button to guarantee that the variable always has a value.
