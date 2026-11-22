# CAUTION

Unlike most of the scripts in this book, this example requires a web server. It does not work on a local machine due to browsers’ security restrictions on remote scripting.

# The HTML File

The HTML for this example is straightforward. It defines a simple form with an Answer field and a Submit button, along with some hooks for the script. The HTML for this example is shown in Listing 11.2.

# LISTING 11.2 The HTML File for the Quiz Example

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>AJAX Quiz Test</title>
<script type="text/javascript" src="ajax.js"></script>
</head>
<body>
<h1>AJAX Quiz Example</h1>
<button id="start_quiz">Start Quiz</button>
<p><strong>Question:</strong><br>
<span id="question">Press Button to Start Quiz</span></p>
<p><strong>Answer:</strong><br>
<input type="text" name="answer" id="answer"></p>
<button id="submit">Submit Answer</button>
<script type="text/javascript" src="quiz.js"></script>
</body>
</html>
```

This HTML file includes the following elements:

+   - The `<script>` tag in the `<head>` section includes the AJAX library you created in the preceding section from the ajax.js file.
+   - The `<script>` tag in the `<body>` section includes the quiz.js file, which will contain the quiz script.
+   - The `<span id="question">` tag sets up a place for the question to be inserted by the script.
+   - The text field with the id value "answer" is where the user will answer the question.
+   - The button with the id value "submit" will submit an answer.
+   - The button with the id value "start_quiz" will start the quiz.