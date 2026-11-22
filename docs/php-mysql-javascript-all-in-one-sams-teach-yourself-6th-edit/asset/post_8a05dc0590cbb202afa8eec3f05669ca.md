
## How JavaScript Fits into a Web Page

Using the `<script>` tag, you can add a short script (in this case, just one line) to a web document, as shown in Listing 4.1. The `<script>` tag tells the browser to start treating the text as a script, and the closing `</script>` tag tells the browser to return to HTML mode. In most cases, you can’t use JavaScript statements in an HTML document except within `<script>` tags. The exception is event handlers, which are described later in this chapter.

### LISTING 4.1 A Simple HTML Document with a Simple Script

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>A Spectacular Time!</title>
</head>
<body>
<h1>It is a Spectacular Time!</h1>
<p>What time is it, you ask?</p>
<p>Well, indeed it is: <br>
<script type="text/javascript">
var currentTime = new Date();
document.write(currentTime);
</script>
</p>
</body>
</html>
```

JavaScript’s `document.write` method, which you’ll learn more about later, sends output as part of the web document. In this case, it displays the current date and time, as shown in Figure 4.1.

In this example, we placed the script within the body of the HTML document. There are actually four places where you might place scripts:

- In the body of the page—In this case, the script’s output is displayed as part of the HTML document when the browser loads the page.

- In the header of the page between the `<head>` tags—Scripts in the header should not be used to create output within the `<head>` section of an HTML document because that would likely result in poorly formed and invalid HTML documents, but these scripts can be referred to by other scripts here and elsewhere. The `<head>` section is often used for functions—groups of JavaScript statements that can be used as a single unit. You will learn more about functions in Chapter 9, “Understanding JavaScript Event Handling.”

- Within an HTML tag, such as <body> or <form>—This is called an event handler, and it enables the script to work with HTML elements. When using JavaScript in event handlers, you don't need to use the <script> tag. You'll learn more about event handlers in Chapter 9.

- In a separate file entirely—JavaScript supports the use of files that can be included by specifying a file in the <script> tag. Although the .js extension is a convention, scripts can actually have any file extension, or none.

![](img/fd1a045802321d7c8ab685a617971216_126_0.png)

FIGURE 4.1 Using document.write to display the current date.

## Using Separate JavaScript Files

When you create more complicated scripts, you'll quickly find that your HTML documents become large and confusing. To avoid this problem, you can use one or more external JavaScript files. These are files with the .js extension that contain JavaScript statements.

External scripts are supported by all modern browsers. To use an external script, you specify its filename in the <script> tag, like so—and don't forget to close the <script> tag using </script>:

```
<script type="text/javascript" src="filename.js"></script>
```

Because you'll be placing the JavaScript statements in a separate file, you don't need anything between the opening and closing <script> tags—in fact, anything between them will be ignored by the browser.

You can create the .js file using a text editor. It should contain one or more JavaScript statements, and only JavaScript—don't include <script> tags, other HTML tags, or HTML comments. Save the .js file in the same directory as the HTML documents that refer to it.

## TIP

External JavaScript files have a distinct advantage: You can link to the same .js file from two or more HTML documents. Because the browser stores this file in its cache, the time it takes your web pages to display is reduced.

## Using Basic JavaScript Events

Many of the useful things you can do with JavaScript involve interacting with the user, and that means responding to events—for example, a link or a button being clicked. You can define event handlers within HTML tags to tell the browser how to respond to an event. For example, Listing 4.2 defines a button that displays a message when clicked.

### LISTING 4.2 A Simple Event Handler

```
<!DOCTYPE html>

<html lang="en">
<head>
<title>Event Test</title>
</head>

<body>
<h1>Event Test</h1>
<button type="button"
onclick="alert('You clicked the button.');">
Click Me!</button>
</body>
</html>
```

In various places throughout this book, you'll learn more about JavaScript's event model and how to create simple and complex event handlers—in some cases, invoking PHP scripts for even greater dynamic experiences as you'll learn in Chapter 11, 'AJAX: Getting Started with Remote Scripting'.

## Exploring JavaScript's Capabilities

If you've spent any time browsing the Web, you've undoubtedly seen lots of examples of JavaScript, even if you were not aware that JavaScript was powering your interactions. Here are some brief descriptions of typical applications for JavaScript.

### Validating Forms

Form validation is a common use of JavaScript, although the form validation features of HTML5 have stolen a lot of JavaScript’s thunder here. A simple script can read values the user types into a form and make sure they’re in the right format, such as ZIP Codes, phone numbers, and email addresses. This type of client-side validation enables users to fix common errors without waiting for a response from the web server telling them that their form submission was invalid.

### Special Effects

One of the earliest, and admittedly most annoying, uses of JavaScript was to create attention-getting special effects—for example, scrolling a message in the browser’s status line or flashing the background color of a page.

These techniques have fortunately fallen out of style, but thanks to the W3C DOM and the latest browsers, some more impressive effects are possible with JavaScript—for example, creating objects that can be dragged and dropped on a page, or creating fading transitions between images in a slideshow. Additionally, some developers use HTML5, CSS3, and JavaScript in tandem to create fully functioning interactive games.

### Remote Scripting (AJAX)

For a long time, one of the greatest limitations of JavaScript was that there was no way for it to communicate with a web server. For example, you could use JavaScript to verify that a phone number had the right number of digits, but you could not use JavaScript to look up the user’s location in a database based on the number.

However, now your scripts can get data from a server without loading a page or sending data back to be saved. These features are collectively known as AJAX (Asynchronous JavaScript and XML), or remote scripting. You’ll learn how to develop AJAX scripts in Chapter 11.

You’ve seen AJAX in action if you’ve used Google’s Gmail mail application, Facebook, or any online news site that allows you to comment on stories, vote for favorites, or participate in a poll (among many other things). All of these use remote scripting to present you with a dynamic user interface that interacts with a server in the background.

## Basic JavaScript Language Concepts

As you build on your knowledge, there are a few foundational concepts you should know that form the basic building blocks of JavaScript.

### Statements

Statements are the basic units of programs, be it a JavaScript or PHP program (or any other language). A statement is a section of code that performs a single action. For example, the following four statements create a new `Date` object and then assign the values for the current hour, minutes, and seconds into variables called `hours`, `mins`, and `secs`, respectively. You can then use these variables elsewhere in your JavaScript code.

```
var now = new Date();
hours = now.getHours();
mins = now.getMinutes();
secs = now.getSeconds();
```

Although a statement is typically a single line of JavaScript, this is not a rule—it’s possible (and fairly common) to break a statement across multiple lines, or to include more than one statement in a single line.

A semicolon marks the end of a statement, but you can also omit the semicolon if you start a new line after the statement—if that is your coding style. In other words, these are three valid JavaScript statements:

```
hours = now.getHours();
mins = now.getMinutes();
secs = now.getSeconds();
```

However, if you combine statements into a single line, you must use semicolons to separate them. For example, the following line is valid:

```
hours = now.getHours(); mins = now.getMinutes(); secs = now.getSeconds();
```

But this line is invalid:

```
hours = now.getHours() mins = now.getMinutes() secs = now.getSeconds();
```

Again, your style is always up to you but I personally recommend always using semicolons to end statements.

### Combining Tasks with Functions

Functions are groups of JavaScript statements that are treated as a single unit—this is a term you’ll use in PHP as well. A statement that uses a function is referred to as a _function call_. For example, you might create a function called `alertMe`, which produces an alert when called, like so:

```
function alertMe() {
 alert("I am alerting you!");
}
```
