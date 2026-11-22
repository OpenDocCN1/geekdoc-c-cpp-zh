
The main part of the QuizMachine.php program simply sets up the opening HTML and calls a series of functions, which do all the real work:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Quiz Builder</title>
<link rel = "stylesheet"
type = "text/css"
href = "quiz.css" />
</head>
<body>
<h1>Quiz Machine</h1>
<?php
getFiles();
showTest();
showEdit();
showLog();
```

The program calls getFiles() first. This function examines a directory and gets a list of the files in that directory. This list of filenames is used in the other functions. The next three functions generate HTML forms. Each form contains a select list that is dynamically generated from the file list. The button corresponding to each form submits the form to the appropriate PHP page.

![](img/0491b556bd59d854a92ff3f00714cc3a_249_0.png)

Make another version of this main page for the people who will take your test. On the new page, you don't even show the administrative options. It's very easy to make such a page. Simply copy the QuizMachine.php program to another file and remove the calls to the showEdit() and showLog() functions.

## Getting the File List

Since most of the code in the QuizMachine program works with a list of files, the getFiles() function shown below is charged with that important task.

```
function getFiles(){
//get list of all files for use in other routines

global $dirPtr, $theFiles;

chdir(".");
$dirPtr = opendir(".");
$currentFile = readdir($dirPtr);
while ($currentFile !== false){
$theFiles[] = $currentFile;
$currentFile = readdir($dirPtr);
} // end while

} // end getFiles
```

The first thing this function does is change the file system so it points at the current directory; then the program sets up a pointer variable to that directory.

![](img/0491b556bd59d854a92ff3f00714cc3a_250_0.png)

The directory that holds the PHP programs is open for anybody to see. You might not want your test files to be so conspicuous. To simplify this example, I kept all the test files in the same directory as the program itself, but you can (and probably should) keep the data files in a different directory. You might store all the data files in a part of your directory that is unavailable to the web (away from your public_html structure, for instance) so that people can't see the answer key by browsing to it. If you do this, change each directory reference throughout the system.

I then created an array called theFiles, which holds every filename in the directory. The theFiles variable is global, so it is shared with the program and other functions that declare a reference to it.

## Showing the 'Take a Test' List

Most of your users don't create or edit quizzes. Instead, they take them. To take a test, the user must choose a test and enter the password associated with it. To simplify choosing a test, the showTest() function grabs all the HTML files in the quiz directory and places them in a select list. The password goes in an ordinary password field. The code in showTest() creates a form that calls the takeQuiz.php program when it is submitted:

```php
function showTest(){
//print a list of tests for user to take

global $theFiles;

//select only quiz html files
$testFiles = preg_grep("/mas/", $theFiles);

//generate the select box first
$selQuiz = " <select name = \"takeFile\">\n";
foreach ($testFiles as $myFile){
$fileBase = substr($myFile, 0, strlen($myFile) - 4);
$selQuiz .= <<<HERE
<option value = "$fileBase">
$fileBase
</option>
HERE;
}
// end foreach
$selQuiz .= " </select>\n";

print <<<HERE
<form action = "takeQuiz.php"
method = "post">

<fieldset>
<h3>Take a quiz</h3>
<label>quiz password</label>
<input type = "password"
name = "password" />

<label>quiz</label>
$selQuiz

<button type = "submit">
Take quiz
</button>
</fieldset>
</form>
HERE;
} // end showTest
```

Although the code is long, almost all of it is pure HTML. The PHP part selects HTML files and places them in the select group. This code fragment uses the preg_grep() to select filenames ending in .mas and creates an option tag for that file.

Note that I stripped out the .mas part of the filename because I won't need it. It would complicate some of the code coming up in the takeQuiz program.

## Showing the Edit List

The showEdit() function works a lot like showTest(), listing the system's master files. It will generally return the same list as the editFiles() list, but I did the work separately, as I want to be able to use all three of these functions independently.

```php
function showEdit(){
// let user select a master file to edit

global $theFiles;
//get only quiz master files
$testFiles = preg_grep("/mas$/", $theFiles);

//generate the select box first
$selEdit = " <select name = \"editFile\"> \n";
foreach ($testFiles as $myFile){
$fileBase = substr($myFile, 0, strlen($myFile) - 4);
$selEdit .= <<<HERE
<option value = "$fileBase">
$fileBase
</option>
HERE;
} // end foreach
// add a 'new quiz' option
$selEdit .= <<<HERE
<option value = "new">
new quiz
</option>

HERE;

$selEdit .= " </select> \n";

//edit a quiz
print <<<HERE
<form action = "editQuiz.php"
    method = "post">

<fieldset>
<h3>Edit a quiz</h3>
<label>admin password</label>
<input type = "password"
    name = "password"
    value = "absolute"/>

<label>quiz</label>
$selEdit

<button type = "submit">
Edit quiz
</button>
</fieldset>
</form>
HERE;

} // end showEdit
```

The showEdit() function is just like showTest() but the form points to the editQuiz.php program and the file list is based on those files ending in .mas.

There's one other subtle but important difference: Look at the code for the select element and you'll see a new quiz option. If the user chooses this option, the editQuiz() function won't try to load a quiz file into memory, but sets up for a new quiz instead.

I preloaded the password into the various password fields for testing purposes. This makes it easy to test your programs, because you don't have to type in the password every time you want to test the code. Of course, you'll want to remove the password before you release the code to the public, or everybody who runs your program will have administrative access.

## Showing the Log List

The last segment is meant for the quiz administrator. It allows the user with administrator access to view the log of any system quiz. This log shows who has taken the test, where and when she took it, and her score. When the user clicks the Submit button associated with this part of the page, the showLog.php program takes over.

```php
function showLog(){
//Let user choose from a list of log files
global $theFiles;
$testFiles = preg_grep("/^log\$/", $theFiles);

//generate the select box first
$sellog = " <select name = \"logFile\"> \n";
foreach ($testFiles as $myFile){
$fileBase = substr($myFile, 0, strlen($myFile) - 4);
$sellog .= <<<HERE
<option value = "$fileBase">
$fileBase
</option>
HERE;
} // end foreach
$sellog .= " </select> \n";

//edit a quiz
print <<<HERE
<form action = "showLog.php"
method = "post">

<fieldset>
<h3>View a quiz log</h3>
<label>admin password</label>
<input type = "password"
name = "password"
value = "absolute" />
<label>quiz</label>
$sellog
<button type = "submit">
View log
</button>
</fieldset>
</form>
HERE;
} // end showLog
```

I decided that all .log files would end with .log, so the program can easily get a list of log files to place in the select group. Note that the list of log files isn't exactly the same as the list of master files, as there will only be a log file if somebody has taken one of the tests.

## Editing a Test

For simplicity's sake, I decided on a very simple test format. The first three lines of the test file contain the test's name, the instructor's e-mail address, and the test's password. The test data itself follows. Each problem takes up one line (although it can wrap freely—a line is defined by a carriage return character. The problem (a question followed by four possible answers and the correct answer. A colon separates each element.

> **IN THE REAL WORLD**
> 
> You think question formatting has too many rules? I agree. This is a limitation of the sequential-file access formatting technique that's storing the data. In Chapters 8-12, you learn ways that aren't quite so picky. However, this is a relatively easy way to store your data, so I wrote the program to assist the process as much as is practical. You generally want to write your program so the user never has to know the underlying data structure. A better solution would be to create a form that automatically stores data in the right structure, but that can wait for an end-of-chapter exercise.
