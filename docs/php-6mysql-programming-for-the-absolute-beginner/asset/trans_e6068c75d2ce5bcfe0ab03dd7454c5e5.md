

calcNumPetals($die4);
calcNumPetals($die5);
} // end printDice

The printDice() function is very concerned with the $numPetals variable, but doesn't need access to $guess. It requests access to $numPetals from the main program. After printing out the "New Roll" message, it resets $numPetals to 0. The value of $numPetals is recalculated each time the dice are rolled.

I got new dice values by calling the rand(1, 6) function six times. I stored each result in a different variable, named $die1 to $die6. To print out an appropriate graphic for each die, I called the showDie() function. I then called the calcNumPetals() function once for each die.

## The showDie() Function

The showDie() function is used to simplify repetitive code. It accepts a die value as a parameter and generates the appropriate HTML code for drawing a die with the corresponding number of dots.

```
function showDie($value){
print <<<HERE
<img src = "die$value.jpg"
height = "100"
width = "100"
alt = "die: $value" />
HERE;
} // end showDie
```

![](img/0491b556bd59d854a92ff3f00714cc3a_118_0.png)

One advantage of using functions for repetitive HTML code is the ease with which you can modify large sections of code. For example, if you wish to change image sizes, change the img tag in this one function. All six die images are changed at once!

## The calcNumPetals Function

The printDice() function also calls calcNumPetals() once for each die. This function receives a die value as a parameter. It also references the $numPetals global variable. The function uses a switch statement to determine how much to add to $numPetals based on the current die's value.

Here's the trick: The center dot of the die is the rose. Any dots around the center dot are the petals. The value 1 has a rose but no petals; 2, 4, and 6 have petals, but no rose; 3 has two petals; 5 has four. If the die roll is 3, $numPetals should be increased by 2; if the roll is 5, $numPetals should be increased by 4.

```
function calcNumPetals($value){
global $numPetals;

switch ($value) {
case 3:
$numPetals += 2;
break;
case 5:
$numPetals += 4;
break;
} // end switch
} // end calcNumPetals
```

The += code is a shorthand notation. The line shown here

```
$numPetals += 2;
```

is exactly equivalent to this line:

```
$numPetals = $numPetals + 2;
```

The first style is much shorter and easier to type, so it's the form most programmers prefer.

## The printForm() Function

The purpose of the printForm() function is to print the form at the bottom of the HTML page. This form is pretty straightforward except for the need to place the hidden field for $numPetals.

```
global $numPetals;

print <<<HERE

<h3>How many petals around the rose?</h3>

<form action = ""
method = "post">
<fieldset>
<input type = "text"
       name = "guess"
       value = "0" />
<input type = "hidden"
       name = "numPetals"
       value = "$numPetals" />
<br />
<input type = "submit" />
</fieldset>
</form>
<p>
<a href = "petalHelp.html">
give me a hint</a>
</p>
HERE;
} // end printForm
```

This code places the form on the page. I could have done most of the form in plain HTML without needing PHP for anything but the hidden field. However, when I start using PHP, I like to have much of my code in PHP. It helps me see the flow of things more clearly (print greeting, print dice, and print form, for example).

## The Ending HTML Code

The final set of HTML code closes everything up. It completes the PHP segment, the font, the centered text, the body, and finally, the HTML itself.

```
?>
</body>
</html>
```

## SUMMARY

You learned a lot in this chapter. You learned several kinds of branching structures, including the if clause, else statements, and the switch structure. You know how to write functions, which make your programs much more efficient and easier to read. You know how to pass parameters to functions and return values from them. You can access global variables from inside functions. You put all these things together to make an interesting game. You should be very proud! In the next chapter, you learn how to use looping structures to make your programs even more powerful.

## CHALLENGES

- 1. Write a program that generates 4-, 10-, or 20-sided dice.
- 2. Write a program that lets the user choose how many sides a die has and print a random roll with the appropriate maximum values. (Don't worry about using images to display the die.)
- 3. Write a Loaded Dice program that half the time generates the value 1 and half the time generates some other value.
- 4. Modify the Story game from Chapter 2, "Using Variables and Input," so the form and the program are one file.
- 5. Create a web page generator. Make a form for the page caption, background color, font color, and text body. Use this form to generate an XHTML page.

## Loops and Arrays

You know a program's basic parts, but your programs can be much easier to write and more efficient when you know some other things. In this chapter, you learn about two very important tools: arrays and looping structures.

Arrays are special variables that form lists. Looping structures repeat certain code segments. As you might expect, arrays and loops often work together. You learn how to use these new elements to make programs that are more interesting. Specifically, you do these things:

- Use the `for` loop to build basic counting structures
- Modify the `for` loop for different kinds of counting
- Use a `while` loop for more flexible looping
- Identify the keys to successful loops
- Create basic arrays
- Write programs that use arrays and loops
- Use session variables to store data
- Store information in hidden fields

### INTRODUCING THE POKER DICE PROGRAM

The main program for this chapter is a simplified dice game. In this game, you are given $100 of virtual money. On each turn, you bet two dollars. The computer rolls five dice. You can elect to keep each die or roll it again. On the second roll, the computer checks for various combinations. You can earn money back for rolling pairs, triples, four or five of a kind, and straights (five numbers in a row). Figures 4.1 and 4.2 illustrate the game in action.

![](img/0491b556bd59d854a92ff3f00714cc3a_123_0.png)

**FIGURE 4.1** After the first roll, you can keep some of the dice by selecting the checkboxes underneath each die

![](img/0491b556bd59d854a92ff3f00714cc3a_123_1.png)

**FIGURE 4.2** The player has earned back some money with a full house!

The basic concepts of this game are much like the ones you use in other chapters' programs. Keeping track of all five dice can get complicated, so this program uses arrays and loops to manage all the information.

### COUNTING WITH THE FOR LOOP

You might want the computer to repeat some sort of action multiple times. Good thing computers excel at repetitive behavior. For example, look at the simpleFor.php program shown in Figure 4.3.

![](img/0491b556bd59d854a92ff3f00714cc3a_124_0.png)

Figure 4.3 This program counts from zero to nine.

While the output of the simpleFor.php program doesn't look all that interesting, it has a unique characteristic. It has only one print statement in the entire program, which is executed 10 different times. Look at the source code to see how it works:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>
simpleFor.php
</title>
</head>
<body>
<h1>A simple for loop</h1>
<div>
<?php
for ($i = 0; $i < 10; $i++){
print "$i <br />\n";
} // end for loop
?>
</div>
</body>
</html>
```

Each number is printed in the line that looks like this:

```
print "$i <br />\n";
```

This line can print only one value, but it happens 10 times. The key to this behavior is the for statement. The for structure has three main parts: a variable declaration, a condition, and an increment statement.

> The \n character signifies a newline or carriage return. This means that the program's HTML source code places each number on a separate line. The <br /> tag ensures that the HTML output also places each number on its own line. While carriage returns in the HTML source don't have much to do with how the output looks, I like my programs' code to be written as carefully as the stuff I build by hand.

### Initializing a Sentry Variable

For loops usually involve an integer (non-decimal) variable. Sometimes the key variable in a loop is referred to as a sentry variable, because it acts like a gatekeeper to the loop. The first part of a for loop definition is a line of code that identifies and initializes the sentry variable to some starting value. In the simple for loop demo, the initialization segment looks like this:

```
$i = 0;
```

