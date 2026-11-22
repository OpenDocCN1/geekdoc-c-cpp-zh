The form's action property points to the wordfind.php program, which is the primary program in the system. I used the post method to send data to the program because I expect to send large strings to the program. The get method allows only small amounts of data to be sent to the server, because that information is encoded into the URL.

The form features basic text boxes for the puzzle name, height, and width. This data determines how the puzzle is built. The wordlist text area is expected to house a list of words, which create the puzzle.

# Setting Up the Response Page

The bulk of the work in the wordFind system happens in the wordFind.php page. This program has a small amount of HTML to set the stage, but the vast bulk of this file is made up of PHP code.

```
<?php session_start() ?>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Word Find Puzzle</title>
<link rel = "stylesheet"
    type = "text/css"
    href = "wordFind.css" />

</head>

<body>

<?php
// word Find
// by Andy Harris, 2008
// for PHP6/MySQL programming for the Absolute Beginner.
// Generates a word search puzzle based on a word list
// entered by user. User can also specify the size of
// the puzzle and print out an answer key if desired
```

Notice the comments at the beginning of the code. Since this program's code is a little more involved than most of the programs you have seen in this book, I decided to comment it more carefully. My comments here basically lay out the plan for this program.