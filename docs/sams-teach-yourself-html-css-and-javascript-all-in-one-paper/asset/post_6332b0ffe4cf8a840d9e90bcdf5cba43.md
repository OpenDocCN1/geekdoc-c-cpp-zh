
## The ajaxRequest Function

The ajaxRequest function handles all the steps necessary to create and send an XMLHttpRequest. First, it creates the XMLHttpRequest object. As noted before, this requires a different command for older browsers and will cause an error if the wrong one executes, so try and catch are used to create the request. First the standard method is used, and if it causes an error, the ActiveX method is tried. If that also causes an error, the ajaxreq variable is set to false to indicate that AJAX is unsupported.

## The ajaxResponse Function

The ajaxResponse function is used as the onreadystatechange event handler. This function first checks the readyState property for a value of 4. If it has a different value, the function returns without doing anything. Next, it checks the status property for a value of 200, which indicates the request was successful. If so, it runs the function stored in the ajaxCallBack variable. If not, it displays the error message in an alert box.

## Using the Library

To use this library, follow these steps:

- Save the library file as ajax.js in the same folder as your HTML documents and scripts.
- Include the script in your document with a <script src> tag. It should be included before any other scripts that use its features.
- In your script, create a function to be called when the request is complete and set the ajaxCallBack variable to the function.
- Call the ajaxRequest() function. Its parameter is the filename of the server-side program or file. (This library supports GET requests only, so you don't need to specify the method.)
- Your function specified in ajaxCallBack will be called when the request completes successfully, and the global variable ajaxreq will store the data in its responseXML and responseText properties.

The two remaining examples in this chapter make use of this library to create AJAX applications.

## Creating an AJAX Quiz Using the Library

Now that you have a reusable AJAX library, you can use it to create JavaScript applications that take advantage of remote scripting. This first example displays quiz questions on a page and prompts you for the answers.

Rather than including the questions in the script, this example reads the quiz questions and answers from an XML file on the server as a demonstration of AJAX.

> CAUTION
> Unlike most of the scripts in this book, this example requires a web server. It will not work on a local machine due to browsers' security restrictions on remote scripting.

## The HTML File

The HTML for this example is straightforward. It defines a simple form with an Answer field and a Submit button, along with some hooks for the script. The HTML for this example is shown in Listing 24.2.

```
LISTING 24.2 The HTML File for the Quiz Example
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Ajax Quiz Test</title>
<script type="text/javascript" src="ajax.js"></script>
</head>
<body>
<h1>Ajax Quiz Example</h1>
<form method="post" action="">
<p><input type="button" value="Start the Quiz" id="startq" /></p>
<span id="question"></span>
<p><strong>Question:</strong></p>
<p><strong>Answer:</strong></p>
<input type="text" name="answer" id="answer" /></p>
<p><input type="button" value="Submit Answer" id="submit" /></p>
</form>
<script type="text/javascript" src="quiz.js"></script>
</body>
</html>
```

This HTML file includes the following elements:

- The <script> tag in the <head> section includes the AJAX library you created in the previous section from the ajax.js file.
- The `<script>` tag in the `<body>` section includes the `quiz.js` file, which will contain the quiz script.
- The `<span id="question">` tag sets up a place for the question to be inserted by the script.
- The text field with the id value "answer" is where the user will answer the question.
- The button with the id value "submit" will submit an answer.
- The button with the id value "startq" will start the quiz.

You can test the HTML document at this time by placing the file on your web server and accessing it via the URL, but the buttons won't work until you add the XML and JavaScript files, as you'll learn about in the next two sections.

## The XML File

The XML file for the quiz is shown in Listing 24.3. I've filled it with a few JavaScript questions, but it could easily be adapted for another purpose.

```
LISTING 24.3 The XML File Containing the Quiz Questions and Answers
<?xml version="1.0" ?>
<questions>
<pq>What DOM object contains URL information for the window?</pq>
<a>Location</a>
<pq>What method of the document object finds the object for an element?</pq>
<a>getElementById()</a>
<pq>If you declare a variable outside a function, is it global or local?</pq>
<a>global</a>
<pq>What is the formal standard for the JavaScript language called?</pq>
<a>ECMAScript</a>
</questions>
```

The `<questions>` tag encloses the entire file and each question and answer are enclosed in `<pq>` and `<a>` tags. Remember, this is XML, not HTML— these are not standard HTML tags, but tags that were created for this example. Because this file will be used only by your script, it does not need to follow a standard format.

To use this file, save it as questions.xml in the same folder as the HTML document. It will be loaded by the script you create in the next section.

Of course, with a quiz this small, you could have made things easier by storing the questions and answers in a JavaScript array. But imagine a much larger quiz, with thousands of questions, or a server-side program that pulls questions from a database, or even a hundred different files with different quizzes to choose from, and you can see the benefit of using a separate XML file.

## The JavaScript File

Because you have a separate library to handle the complexities of making an AJAX request and receiving the response, the script for this example only needs to deal with the action for the quiz itself. Listing 24.4 shows the JavaScript file for this example.

### Listing 24.4 The JavaScript File for the Quiz Example

```
// global variable qn is the current question number
var qn=0;
// load the questions from the XML file
function getQuestions() {
  obj=document.getElementById("question");
  obj.firstChild.nodeValue=("please wait");
  ajaxCallback = nextQuestion;
  ajaxRequest("questions.xml");
}
// display the next question
function nextQuestion() {
  questions = ajaxreq.responseXML.getElementsByTagName("q");
  obj=document.getElementById("question");
  if (qn < questions.length) {
    q = questions[qn].firstChild.nodeValue;
    obj.firstChild.nodeValue=q;
  } else {
    obj.firstChild.nodeValue="no more questions";
  }
}
// check the user's answer
function checkAnswer() {
  answers = ajaxreq.responseXML.getElementsByTagName("a");
  a = answers[qn].firstChild.nodeValue;
  answerfield = document.getElementById("answer");
  if (a == answerfield.value) {
    alert("Correct!");
  } else {
    alert("Incorrect. The correct answer is: " + a);
  }
```

### LISTING 24.4 Continued

```
}
qn = qn + 1;
answerfield.value="";
nextQuestion();
}

// Set up the event handlers for the buttons
obj=document.getElementById("start");
obj.onclick=getQuestions;
ans=document.getElementById("submit");
ans.onclick=checkAnswer;
```

This script consists of the following:

- The first var statement defines a global variable, qn, which will keep track of which question is currently displayed. It is initially set to zero for the first question.
- The getQuestions() function is called when the user clicks the Start Quiz button. This function uses the AJAX library to request the contents of the questions.xml file. It sets the ajaxCallback variable to the nextQuestion() function.
- The nextQuestion() function is called when the AJAX request is complete. This function uses the getElementsByTagName() method on the responseXML property to find all the questions (<q> tags) and store them in the questions array.
- The checkAnswer() function is called when the user submits an answer. It uses getElementsByTagName() to store the answers (<ans> tags) in the answers array, and then compares the answer for the current question with the user's answer and displays an alert indicating whether they were right or wrong.
- The script commands after this function set up two event handlers. One attaches the getQuestions() function to the Start Quiz button to set up the quiz; the other attaches the checkAnswer() function to the Submit button.

## Testing the Quiz

To try this example, you'll need all four files in the same folder: ajax.js (the AJAX library), quiz.js (the quiz functions), questions.xml (the questions), and the HTML document. All but the HTML document need to have the correct filenames so they will work correctly. Also, remember that because it uses AJAX, this example requires a web server.
