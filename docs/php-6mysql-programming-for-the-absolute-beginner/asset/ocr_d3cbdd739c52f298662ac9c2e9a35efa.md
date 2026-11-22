```
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Quiz Builder</title>
<link rel = "stylesheet*"
      type = "text/css"
      href = "quiz.css" />
</head>
<body>
<p class = "error">
Incorrect Password.<br />
You must have a password in order to take this quiz.
</p>
</body>
</html>
```

```
HERE;
} // end if
?>
```

The password associated with a test is stored in the test file, so once I know which test the user wants to take, I can open that file and extract the password. The password is stored in the file's third line. The only way to get to it with a sequential access file is to load the first two lines into a dummy variable and then load the password into a variable called $magicWord. If the user indicates a password that matches $magicWord, I use the readFile() function to send the contents of the quiz HTML page to the browser. If not, I send a message indicating the password was incorrect.

![](bbox=[0.095, 0.745, 0.205, 0.805])

This is a dandy place to set up a little more security. I keep a log file of every access in a production version of this system, so I know if somebody has been trying to get at my system 1,000 times from the same machine within a second (a sure sign of some kind of automated attack) or other mischief. I can also check to see that later on when a page has been submitted, it comes from the same computer that requested the file in the first place. I can also check the request and submission times to reject quizzes that have been out longer than my time limit.