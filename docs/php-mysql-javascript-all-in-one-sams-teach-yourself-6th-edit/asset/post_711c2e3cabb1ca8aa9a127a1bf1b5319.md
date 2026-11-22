
## Using the JavaScript Console to Debug JavaScript

As you develop more complex JavaScript applications, you’re going to run into errors from time to time. JavaScript errors are usually caused by mistyped JavaScript statements.

To see an example of a JavaScript error message, modify the statement you added in the preceding section. We’ll use a common error: omitting one of the parentheses. Change the last document.write statement in Listing 4.1 to read as follows:

```
document.write(currentTime);
```

Save your HTML document again and load the document into the browser. Depending on the browser version you’re using, one of two things will happen: Either an error message will be displayed or the script will simply fail to execute.

If an error message is displayed, you’re halfway to fixing the problem by adding the missing parenthesis. If no error was displayed, you should configure your browser to display error messages so that you can diagnose future problems:

- In Firefox, you can select the Developer option, then Browser Console from the main menu.
- In Chrome, select More Tools, Developer Tools from the main menu. A console displays in the bottom of the browser window. The console is shown in Figure 4.2, displaying the error message you created in this example.
- In Microsoft Edge, select F12 Developer Tools from the main menu.

The error we get in this case is Uncaught SyntaxError and it points to line 15. In this case, clicking the name of the script takes you directly to the highlighted line containing the error, as shown in Figure 4.3.

Most modern browsers contain JavaScript debugging tools such as the one you just witnessed. These tools will be incredibly useful to you as you begin your journey in web application development.

![](img/fd1a045802321d7c8ab685a617971216_139_0.png)

FIGURE 4.2 Showing an error in the JavaScript console in Chrome.

![](img/fd1a045802321d7c8ab685a617971216_139_1.png)

FIGURE 4.3 Chrome helpfully points out the offending line.

## Summary

In this chapter, you learned what web scripting is and what JavaScript is. You also learned how to insert a script into an HTML document or refer to an external JavaScript file, what sorts of things JavaScript can do, and how JavaScript differs from other web languages. You also wrote a simple JavaScript program and tested it using a web browser.

In the process of writing this script, you have used some of JavaScript's basic features: variables, the document.write statement, and functions for working with dates and times. You were also introduced to the concept of JavaScript functions, objects, event handlers, conditions, and loops.

Additionally, you learned how to use JavaScript comments to make your script easier to read, and we looked at a simple example of an event handler. Finally, you were introduced to JSON, a data interchange format that is commonly used by JavaScript-based applications, and what happens when a JavaScript program runs into an error (and how to debug it).

Now that you've learned a bit of JavaScript syntax, you're ready to build on that in future chapters. But before that, take a moment in the next chapter to learn a similar set of basic information about a server-side scripting language: PHP.

## Q&A

**Q.** Do I need to test my JavaScript on more than one browser?

**A.** In an ideal world, any script you write that follows the standards for JavaScript will work in all browsers, and 98% of the time (give or take) that's true in the real world. But browsers do have their quirks, and you should test your scripts in Chrome, Internet Explorer, and Firefox at a minimum.

**Q.** When I try to run my script, the browser displays the actual script in the browser window instead of executing it. What did I do wrong?

**A.** This is most likely caused by one of three errors. First, you might be missing the beginning or ending `<script>` tags. Check them, and then also verify that the first reads `<script type="text/JavaScript">`. Finally, your file might have been saved with a `.txt` extension, causing the browser to treat it as a text file. Rename it to `.htm` or `.html` to fix the problem.

**Q.** I've heard the term object-oriented applied to languages such as C++ and Java. If JavaScript supports objects, is it an object-oriented language?

**A.** Yes, although it might not fit some people's strict definitions. JavaScript objects do not support all the features that languages such as C++ and Java support, although the latest versions of JavaScript have added more object-oriented features.

## Workshop

The Workshop contains quiz questions and exercises to help you solidify your understanding of the material covered. Try to answer all questions before looking at the “Answers” section that follows.

### Quiz

- 1. When a user views a page containing a JavaScript program, which machine actually executes the script?
  - A. The user's machine running a web browser
  - B. The web server
  - C. A central machine deep within Netscape's corporate offices

- 2. What software do you use to create and edit JavaScript programs?
  - A. A browser
  - B. A text editor
  - C. A pencil and a piece of paper

- 3. What are variables used for in JavaScript programs?
  - A. Storing numbers, dates, or other values
  - B. Varying randomly
  - C. Causing high-school algebra flashbacks

- 4. What should appear at the very end of a JavaScript script embedded in an HTML file?
  - A. The <script type="text/javascript"> tag
  - B. The </script> tag
  - C. The END statement

- 5. Which of the following is executed first by a browser?
  - A. A script in the <head> section
  - B. A script in the <body> section
  - C. An event handler for a button

### Answers

- 1. A. JavaScript programs execute on the web browser. (There is actually a server-side version of JavaScript, but that's another story.)
- 2. B. Any text editor can be used to create scripts. You can also use a word processor if you're careful to save the document as a text file with the .html or .htm extension.
- 3. A. Variables are used to store numbers, dates, or other values.
- 4. B. Your script should end with the </script> tag.
- 5. A. Scripts defined in the <head> section of an HTML document are executed first by the browser.

### Exercises

- Examine the simple time display script you created and comment the code to explain everything that is happening all along the way. Verify that the script still runs properly.
- Use the techniques you learned in this chapter to create a script that displays the current date and time in an alert box when the user clicks a link.

## CHAPTER 5
Introducing PHP

### What You'll Learn in This Chapter:

- How PHP works with the web server as a "server-side" language
- How to include PHP code in a web page
- Beginning and ending PHP scripts
- How to use HTML, JavaScript, and PHP in the same file

In the first four chapters of this book, you worked with client-side or front-end languages: HTML and JavaScript. In this chapter, you'll learn a bit about PHP, which is a server-side scripting language that operates on a web server. You'll learn how to include PHP code into your HTML documents and how these scripts are executed when you refer to a page in your web browser that accesses a remote web server. This is a short chapter that is meant to be a bridge between the front end functionality you just learned about, and the backend functionality that you'll pick up again in Part III of this book.

### How PHP Works with a Web Server

Often, when a user submits a request to a web server for a web page, the server reads a simple HTML file (that may or may not include JavaScript) and sends its contents back to the browser in response. If the request is for a PHP file, or for an HTML document that includes PHP code, and the server supports PHP, then the server looks for PHP code in the document, executes it, and includes the output of that code in the page in place of the PHP code. Here's a simple example:

```html
<!DOCTYPE html>
<html>
<head>
    <title>There's PHP in Here!</title>
</head>
<body>
    <?php echo "Howdy!"; ?>
</body>
</html>
```
