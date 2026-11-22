
```php
//save the index to the local file system
$fp = fopen("imageIndex.html", "w");
fputs ($fp, $output);
fclose($fp);
//readfile("imageIndex.html");
```

```php
print <<<HERE
<p>
<a href = "$dirName/imageIndex.html">
image index
</a>
</p>
HERE;
```

I use a foreach loop to step through each $imageFiles array element. I add the HTML to generate a thumbnail version of each image to a variable called $output. Finally, I open a file called imageIndex.html in the current directory for writing, put the value of $output to the file, and close the file handle. Finally, I add a link to the file.

You might be tempted to use a readFile() command to immediately view the contents of the file. I was. This may not work correctly, because the web browser assumes the imageList.php directory is the current directory. Inside the program, I changed to another directory within the local file system, but the web browser has no way of knowing that. The HTML was full of broken links when I did a readFile(), because all the relative links in the HTML page pointed towards files in another directory. When I add a link to the page instead, the web browser itself can find all the images, because the HTML files and the images are both in the same directory.

## WORKING WITH FORMATTED TEXT

Text files are easy to work with, but they are extremely unstructured. Sometimes you might want to impose a bit of formatting on a text file to work with data. You learn some more formal data management skills in the next couple of chapters, but with a few simple tricks, you can do quite a lot with plain text files.

## Introducing the mailMerge.php Program

To illustrate how to use text files for basic data storage, I created a simple mail-merge program. The results are shown in Figure 6.9.

You can see that the same letter was used repeatedly, each time with a different name and e-mail address. The name and e-mail information was pulled from a file.

![](img/0491b556bd59d854a92ff3f00714cc3a_244_0.png)

**FIGURE 6.9**
This program creates form letters from a simple data file.

## Determining a Data Format

The data file (shown in Figure 6.10) for this program is simply a file created in Notepad. Each line consists of a name and an e-mail address, separated by a tab character.

![](img/0491b556bd59d854a92ff3f00714cc3a_244_1.png)

This particular format (one line per record, tab-separated fields) is called a tab-delimited file. Because you can easily create a tab-delimited file in a text editor, spreadsheet, or any other kind of program, such files are popular. It's often quite easy to use another character as a separator. Spreadsheet programs often save in a comma-delimited format (CSV for comma-separated values) but string data does not work well in this format because it might already have embedded commas.

![](img/0491b556bd59d854a92ff3f00714cc3a_245_0.png)

FIGURE 6.10 The data is stored in a simple text file.

## Examining the mailMerge.php Code

The basic strategy for the mailMerge.php program is very simple. Take a look at the code and you might be surprised at how easy it is:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Mailing List</title>
</head>
<body>
<?php
//Simple Mail merge
//presumes tab-delimited file called maillist.dat
$theData = file("maillist.dat");
foreach($theData as $line){
$line = rtrim($line);
print "<h3>$line</h3>\n";
list($name, $email) = split("\t", $line);
print "<p>Name: $name</p>\n";

$message = <<<HERE

TO: $email:
Dear $name:

Thanks for being a part of the spam aficionado forum. You asked to
be notified whenever a new recipe was posted. Be sure to check our web
site for the delicious 'spam flambe with white sauce and cherries' recipe.

Sincerely,

Sam Spam,
Host of Spam Aficionados.

HERE;

print "<pre>$message</pre>\n";

} // end foreach

?>
</body>
</html>
```

## Loading Data with the file() Command

The first step is loading the data into the form. Instead of using the file pointer technique, I use a special shortcut. The file() command takes a filename and automatically loads that file into an array. Each line of the file becomes an element of the array. This is especially useful when your text file contains data, because each line in my data file represents one individual's data.

The file() command is so easy you might be tempted to use it all the time. The command loads the entire file into memory, so you should only use it for relatively small files. When you use the fgets() technique, you only need one line from the file in memory at a time, so the fgets() method can be effectively used on any size file without affecting performance. Using file() on a very large file can be extremely slow and could potentially crash your server.

You might recall the split() function from Chapter 5, “Better Arrays and String Handling.” This function separates string elements based on some delimiter. We use the split() function inside a foreach loop to break each line into its constituent values. In this program I’m using the tab character (\t) as the delimiter.

However, I really don’t want an array in this situation. Instead, I want the first value on the line to be read into the $name variable, and the second value stored in $email. The list() function allows you to take an array and distribute its contents into scalar (non-array) variables. In this particular situation, I never stored the results of the split() function in an array at all, but immediately listed the contents into the appropriate scalar variables. Once the data is in the variables, you can easily interpolate it into a mail-merge message.

The next obvious step for this program is to automatically send each message as an e-mail. PHP provides a function called mail(), which makes it quite easy to add this functionality. However, the function is dependent on how the server is set up and doesn’t work with equal reliability on every server.

Also, there are good and not-so-good reasons to send e-mail through a program. It’s completely legitimate to send e-mails to people when they request it or to have a program send you e-mails when certain things happen. For example, my own more secure version of the tester program sends an e-mail when conditions indicate potential cheating. A program that sends unsolicited e-mail to people is rude and causes bad feelings about your site.

## CREATING THE QUIZMACHINE.PHP PROGRAM

The quiz tool from the beginning of this chapter is an entire system of programs designed to work together—in this case, five different programs. Each quiz is stored in two separate files, which the programs automatically generate. Figure 6.11 illustrates how the various programs fit together.

![](img/0491b556bd59d854a92ff3f00714cc3a_248_0.png)

FIGURE 6.11
This diagram illustrates the user's movement through the Quiz Machine system.

The QuizMachine.php program is the entry point to the system for both the test administrator and the quiz taker. The program essentially consists of three forms that allow access to the other parts of the program. To ensure a minimal level of security, all other programs in the system require password access.

The QuizMachine.php program primarily serves as a gateway to the other parts of the system. If the user has administrative access (determined by a password), he can select an exam and call the editQuiz.php page. This page loads the quiz's actual master file (if it already exists) or sets up a prototype quiz and places the quiz data in a web page as a simple editor. The editQuiz program calls the writeQuiz.php program, which takes the results of the editQuiz form and writes it to a master test file and an HTML page.

If the user wants to take a quiz, the system moves to the takeQuiz.php page, which checks the user's password and presents the quiz if authorized. When the user indicates he is finished, the gradeQuiz.php program grades the quiz and stores the result in a text file.

Finally, the administrator can examine the log files resulting from any of the quizzes by indicating a quiz from the quizMachine page. The showLog.php program displays the appropriate log file.

## Building the QuizMachine.php Control Page

The heart of the quiz system is the QuizMachine.php page. The user directly enters this page only. All the other parts are called from this page or from one of the pages it calls. This page acts as a control panel. It consists of three parts, which correspond to the three primary jobs this system can do: writing or editing quizzes, taking quizzes, and analyzing quiz results. In each of these cases, the user has a particular quiz in mind, so the control panel automatically provides a list of appropriate files in each segment. Also, each of these tasks requires a password.
