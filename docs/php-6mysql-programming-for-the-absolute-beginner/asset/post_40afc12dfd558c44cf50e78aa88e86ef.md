
It specifies that the sentry variable be called $i and its starting value be 0.

## IN THE REAL WORLD

You might wonder why the sentry variable is called $i. Like most variables, it's best if sentry variables have a name that suits their purpose. Sometimes, however, a for loop sentry is simply an integer and doesn't have any other meaning. In those situations, an old programming tradition is often called into play.

In the Fortran language (one of the earliest common programming languages), all integer variables had to begin with the letters i, j, and a few other characters. Fortran programmers would commonly use i as the name of generic sentry variables. Even though most modern programmers have never written a line of Fortran code, the tradition remains. It's amazing how much folklore exists in such a relatively new activity as computer programming.

Computer programs frequently begin counting with zero, so I initialized $i to 0 as well.

Although the $i = 0; segment looks like (and is) a complete line of code, it is usually placed on the same line as the other parts of the for loop construct.

## Setting a Condition to Finish the Loop

Getting a computer to repeat behavior is the easy part. The harder task comes when trying to get the computer to stop correctly. The second part of the for loop construct is a condition. When this condition is evaluated as TRUE, the loop should continue. The loop should exit as soon as the condition is evaluated to FALSE. In this case, I set the condition as $i < 10. This means that as long as the variable $i has a value less than 10, the loop continues. As soon as the program detects that $i has a value equal to or larger than 10, the loop exits. Usually a for loop's condition checks the sentry variable against some terminal or ending value.

## Changing the Sentry Variable

The final critical element of a for loop is some mechanism for changing the value of the sentry variable. At some point the value of $i must become 10 or larger or the loop continues forever. In the basicLoop program, the part of the for structure that makes this happen looks like $i++. The notation $i++ is just like saying add one to $i or $i = $i + 1. The ++ symbol is called an increment operator because it provides an easy way to increment (add 1) to a variable.

## Building the Loop

Once you've set up the parts of the for statement, the loop itself is easy to use. Place braces ({}) around your code and indent all code that's inside the loop. You can have as many lines of code as you wish inside a loop, including branching statements and other loops.

The sentry variable has special behavior inside the loop. It begins with the initial value. Each time the loop repeats, it is changed as specified in the for structure, and the interpreter checks the condition to ensure that it's still true. If so, the code in the loop occurs again.

In the case of the basicArray program, $i begins as 0. The first time the print statement occurs, it prints 0 because that is the current value of $i. When the interpreter reaches the right brace that ends the loop, it increments $i by 1 (following the $i++ directive in the for structure) and checks the condition ($i < 10).

Because 0 is less than 10, the condition is true and the code inside the loop occurs again. Eventually, the value of $i becomes 10, so the condition ($i < 10) is no longer true. Program control then reverts to the next line of code after the end of the loop, which ends the program.

Although the sentry variable is an ordinary variable, it should not be changed inside the loop. Let the for loop instructions do all the work.

## Modifying the for Loop

Once you understand for loop structure basics, you can modify it in a couple of interesting ways. You can build a loop that counts by fives or that counts backwards.

## Counting by Fives

The countByFive.php program shown in Figure 4.4 illustrates a program that counts by fives.

![](img/0491b556bd59d854a92ff3f00714cc3a_128_0.png)

FIGURE 4.4 This program counts by fives using only one print statement.

The program is very much like the basicArray program, but with a couple of twists.

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>
Counting By Fives
</title>
</head>
<body>
<h1>Counting By Fives</h1>
<?php
print "<p> \n";
for ($i = 5; $i <= 50; $i+= 5){
print "$i <br />\n";
} // end for loop
print "</p> \n";
?>
</body>
</html>
```

The only thing I changed was the various parameters in the for statement. Since it seems silly to start counting at 0, I set the initial value of $i to 5. I decided to stop when $i reached 50 (after 10 iterations). Each time through the loop, $i is incremented by five.

The += syntax in the following code increments a variable: $i += 5;

The above is the same thing as this:

```
$i = $i + 5;
```

## Counting Backwards

It is fairly simple to modify a for loop so it counts backwards. Figure 4.5 illustrates this feat.

![](img/0491b556bd59d854a92ff3f00714cc3a_129_0.png)

FIGURE 4.5 This loop now counts backwards.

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
print "$i <br />\n";
} // end for loop
print "</p> \n";
?>
</body>
</html>
```

If you understand how for loops work, the changes all make sense. I'm counting backwards this time, so $i begins with a large value (in this case 10). The condition for continuing the loop is now $i > 0, which means the loop continues as long as $i is greater than 0. The loop ends as soon as $i is 0 or less.

Note that rather than adding a value to $i, this time I decrement by 1 each time through the loop. If you're counting backwards, be very careful that the sentry variable has a mechanism for getting smaller. Otherwise, the loop never ends. Recall that $i++ adds 1 to $i; $i-- subtracts 1 from $i.

## USING A WHILE LOOP

PHP, like most languages, provides another kind of looping structure even more flexible than the for loop. You can use the while loop when you know how many times something will happen, just like a for loop. Figure 4.6 shows how a while loop can work much like a for loop.

## Repeating Code with a while Loop

The code for the while.php program is much like the for loop example, but you can see that the while loop is a little bit simpler:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>
A simple While Loop
</title>
</head>
<body>
<h1>A simple while loop</h1>
<div>
<?php
$i = 1;
while ($i <= 10){
print "$i <br />\n";
$i++;
} end while
?>
</div>
</body>
</html>
```

The while loop shown in Figure 4.6 requires only one parameter, which is a condition. The loop continues as long as the condition is evaluated as TRUE. As soon as the condition is evaluated as FALSE, the loop exits.

![](img/0491b556bd59d854a92ff3f00714cc3a_132_0.png)

FIGURE 4.6 Although this program's output looks a lot like the basic for loop, it uses a different construct to achieve the same result.

This particular program starts by initializing the variable $i, then checking to see if it's greater than or equal to 10 in the while statement. Inside the loop body, the program prints the current value of $i and increments $i.

## Recognizing Endless Loops

The flexibility of the while construct gives it power, but with that power comes potential for problems. while loops are easy to build, but a loop that works improperly can cause a lot of trouble. It's possible that the code in the loop will never execute at all. Even worse, you might have some sort of logical error that causes the loop to continue indefinitely. As an example, look at the badwhile.php code:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">

<head>
<title>
