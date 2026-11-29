
## 11.2 Case Study: Multiplication Quiz

Suppose we want to write a page that asks the user multiplication problems between two numbers. When the user types an answer and presses Enter, the program will see whether the guess was correct, and give the user a point if so. The quiz is timed; the page will show a timer that starts at 5 seconds and counts downward. If the user cannot make a guess before the 5 seconds are up, the next problem will be shown and the user will receive no points. The desired appearance of the page is shown in Figure 11.2.

![](img/b9238616310716971170a44e5b96fc70_445_0.png)

### Figure 11.2 Multiplication quiz, desired appearance

Since this is a large and tricky problem to solve, we'll need to break it down into steps. A good set of steps for solving this problem are the following:

- 1. Create the initial HTML and CSS code.
- 2. Write the JavaScript code to create a random multiplication problem.
- 3. Write the JavaScript code to let the user make a guess and determine whether that guess is correct or incorrect, giving points accordingly.
- 4. Add the timer code so that the user is limited to 5 seconds and is marked incorrect if the problem is not solved within that time.

### 11.2.1 Initial HTML/CSS Content

The page will need to have some CSS and JavaScript code, so let's begin our file by creating a head section that links to multquiz.css and multquiz.js files, both as yet unwritten. We will also want to link to the Prototype library. Example 11.28 shows the relevant portion of the HTML.

```
<!DOCTYPE html>
<html>
<head>
    <title>Marvelous Multiplication Quiz</title>
    <link href="multquiz.css" type="text/css" rel="stylesheet" />
    <script src="prototype.js" type="text/javascript"></script>
    <script src="multquiz.js" type="text/javascript"></script>
</head>
<body>
<!-- body contents ... -->
</body>
</html>
```

### Example 11.28 Page head section

The body section of the page should start with a heading and then contain a main section with three field sets in it, one for each of the boxes shown in the expected output. Example 11.29 shows the outline of this HTML code.

```
<body>
<h1>Multiplication Quiz</h1>
<div id="main">
<!-- 3 fieldsets ... -->
</div>
<p>You have 5 seconds for each problem. How many can you solve?</p>
</body>
```

### Example 11.29 Skeleton of page body

The first field set, shown in Example 11.30, has a label of "Time" and will display how many seconds are left to guess the current problem. This number of seconds will change as time passes, so we'll wrap a span around the number of seconds with an id of time so we can manipulate it using the DOM later.

```
<fieldset>
<legend>Time</legend>
<div><span id="time">5</span> sec</div>
</fieldset>
```

### Example 11.30 Time field set

The second field set displays information about the current multiplication problem. There will be two numbers to multiply, which we'll represent as spans with ids of num1 and num2. Next to these spans there will be an input text box for the user to type his/her guess. Let's restrict ourselves to numbers between 1 and 20 to keep the game from being too difficult. The product of any two numbers in that range will be three digits or fewer, so we'll use 3 as our size and maxlength for the text box. Example 11.31 shows the code.

```
<fieldset>
<legend>Current Problem</legend>
<div>
<span id="num1"></span> * <span id="num2"></span> =
<input id="guess" type="text" size="3" maxlength="3" />
</div>
</fieldset>
```

### Example 11.31 Current problem field set

The third and final field set shows information about the player's current score; its code is shown in Example 11.32. As with the other field sets, we use spans to represent text that will change in our JavaScript code, namely the number of correct guesses and the total problems shown so far.

```
<fieldset>
<legend>Score</legend>
<div>
<span id="correct">0</span> / <span id="total">0</span>
</div>
</fieldset>
```

### Example 11.32 Score field set

The appearance of the page after writing all of the preceding code is shown in Figure 11.3.

### Multiplication Quiz

![](img/b9238616310716971170a44e5b96fc70_447_0.png)

You have 5 seconds for each problem. How many can you solve?

### Figure 11.3 Multiplication quiz HTML-only appearance

The CSS code for the page and its resulting appearance are shown in Example 11.33. Most of the code is straightforward stuff like fonts and margins. The trickiest part is lining up the field sets into a single horizontal row. We’ll achieve this by making them float to the left and setting each to have a width of 12em. We’ll make the overall main area 40em wide and centered horizontally using auto margins. An important detail is to set the overflow of main to hidden so it will extend downward to contain its floating content, so the paragraph below is not covered up. (See the Layout chapter if you need to review the material about making floating elements fit.)

```
/* CSS code for multiplication quiz example */
body, input {
    font-family: "Calibri", "Verdana", "Arial", sans-serif;
}
fieldset {
    float: left;
    margin-left: 1em;
    width: 12em;
}
fieldset h1, p {
    text-align: center;
}
#main {
    margin-left: auto;
    margin-right: auto;
    overflow: hidden;
    width: 40em;
}
```

### Multiplication Quiz

![](img/b9238616310716971170a44e5b96fc70_448_0.png)

### Example 11.33 Multiplication quiz CSS code

## 11.2.2 Problems and Guesses

Now let's tackle some JavaScript code for our page. There are a lot of aspects to the page's behavior, and it would be difficult to tackle all of them at once. For now let's ignore the timer and just give the user infinite time to think of an answer. Let's focus first on the task of creating random multiplication problems for the user to solve and on determining whether the user has solved a given problem correctly. There are several subtasks here:

- When the page first loads up, we need to create a random multiplication problem. To do this, we must choose two random numbers and put them onto the page.
- When the user presses Enter on the input text box, we should check if the guess is correct.
- If so, we should give the user a point. We should also increment the total problems by 1.
- After any guess (correct or not), we need to create and display the next random problem.

It sounds like in a couple of places we'll need to be able to create a new random problem. Since we don't want to redundantly repeat this code, let's create a nextProblem function that picks the two random values from 1-20. The user will also want us to clear the text in the input box when each new problem starts, in case anything had been typed there previously. Example 11.34 shows the code.

```
var MAX_VALUE = 20; // largest number that could be used in a problem
// Chooses two new random numbers for the next quiz problem.
function nextProblem() {
  $("num1").innerHTML = parseInt(Math.random() * MAX_VALUE) + 1;
  $("num2").innerHTML = parseInt(Math.random() * MAX_VALUE) + 1;
  $("guess").clear();
}
```

### Example 11.34 Creating a random problem

When the window loads, we should call this nextProblem function to set up the first multiplication problem. Rather than window.onload, we'll use Prototype's dom:loaded event for better responsiveness. Example 11.35 shows this code and the page's new appearance, now with a different random problem displayed each time you reload it.

```
// Sets up event handler for when the page loads (a la window.onload).
document.observe("dom:loaded", function() {
  nextProblem();
});
```

![](img/b9238616310716971170a44e5b96fc70_449_0.png)

### Example 11.35 Window load code and initial appearance

Now let's tackle the behavior for when the user makes a guess. We could attach an event handler to the keydown event of the text box, but the only key that interests us is when the user presses the Enter key after typing an answer. If that's all you want to handle, the better way is to attach a change handler to the input box, as shown in Example 11.36.

```
document.observe("dom:loaded", function() {
  nextProblem();
  $("guess").observe("change", guessChange);
});
```

```
// Called when player's guess changes. Checks whether guess is correct.
function guessChange(event) {
  ...
```

### Example 11.36 Listening to change event

To detect whether the player's guess is correct, we must grab the user's guess (the value of the guess text box) with the $F function and also grab the two numbers that we've previously chosen. We can check whether the guess is equal to the product of the two randomly chosen numbers. If so, we should give the player a point. Regardless of whether it is correct, we should increment the total number of problems shown so far, then move on to the next problem. The implementation is shown in Example 11.37, along with the page appearance after a few correct and incorrect guesses.
