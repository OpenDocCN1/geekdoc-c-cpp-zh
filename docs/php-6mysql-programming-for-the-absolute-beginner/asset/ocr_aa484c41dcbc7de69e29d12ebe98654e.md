# # WRITING THE POKER DICE PROGRAM

It's time to take another look at the Poker Dice program that made its debut at the beginning of this chapter. As usual, this program doesn't do anything you haven't already learned. It is a little more complex than the trivial sample programs I show you in this chapter, but it's surprisingly compact considering how much it does. It won't surprise you that arrays and loops are the secret to this program's success.

# ## Setting Up the XHTML

As always, a basic XHTML page serves as the foundation for the PHP program. Note that because this program will use a session variable to keep track of the player's cash, it begins with a special PHP segment to start the session.

Remember, if you're using sessions, the session_start() function needs to be the very first line, even before the XHTML begins.

The rest of the header loads up a CSS file and sets up the title.

```
<?php session_start(); ?>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>poker dice</title>
<link rel = "stylesheet"
type = "text/css"
href = "pd.css" />
</head>

<body>

<h1>pokerDice.php</h1>
<?php
```

# ## Building the Main Code Body

The Poker Dice program is long enough to merit functions. I broke it into smaller segments here, but you may want to look at its entirety, which is on the CD that accompanies this book.

The main part of the code sets up the general program flow. Most of the work is done in other functions called from this main area.