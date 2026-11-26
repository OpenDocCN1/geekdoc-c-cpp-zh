
## TRY IT YOURSELF

### Creating a User Script
continued

### NOTE
To avoid conflicts with existing event handlers within web pages, this example uses the `addEventListener()` method to add the event handler. This method defines an event handler without overwriting existing events. In Internet Explorer, it uses the similar `attachEvent()` method.

### TIP
This script runs on all sites by default. If you only want the macros to work on certain sites, you can change the `@include` directive to specify them. If the script causes trouble on some sites, you can exclude them with `@exclude`.

## How It Works

This user script begins with the usual comment metadata. The `@include` command specifies a wildcard, `*`, so the script will work on all sites. The actual work is done in the `textmacro()` function. This function begins by defining the macros that will be available:

```
zmacros = [
[".mm", "Michael Moncur"],
[".js", "JavaScript"],
[".co", "See you later."]
];
```

This example defines three macros using a two-dimensional array. To make the script useful to you, define your own. You can have any number of macros—just add a comma after the last macro line and add your items before the closing bracket.

Next, the function uses the target property to find the text area in which you’re currently typing. Next, it uses a `for` loop to do a search and replace within the text area’s `value` property for each of your macros.

The section of code after the `textmacro()` function sets up an event handler for each text area. First, it uses `getElementsByTagName()` to find all the text areas, and then it uses a `for` loop to add an `onkeydown` event handler to each one.

## Using This Script

To use this script, first make sure you’ve installed and enabled Greasemonkey as described earlier this chapter. Save the script as `textmacro.user.js`. You can then install the user script.

After the script is installed, try loading any page with a text area. You should be able to type a macro, such as `.jd` or `.js`, followed by another character such as a space, within the text area and see it instantly expand into the correct text.

## Summary

In this chapter, you’ve learned how to use Greasemonkey for Firefox—and its counterpart for Internet Explorer, Trixie—to enable user scripting in your browser. You’ve learned how user scripts work and how to install and manage them. Finally, you created two examples of functioning user scripts.

## Q&A

Q. Is there any way to prevent users from using Greasemonkey while viewing my site?

A. Because Greasemonkey affects only the user who installed it, it's usually harmless to allow it. If you still want to prevent its use, this is difficult, but not impossible, and varies with different versions of Greasemonkey. Search the Web to find current solutions.

Q. What if I want to do something more sophisticated, such as modifying Firefox's menu?

A. This capability does not exist in Greasemonkey, but Firefox extensions are also written in JavaScript. In fact, you can compile a user script into a Firefox extension, and then add more advanced features. See http://www.ghacks.net/2009/08/31/greasemonkey-to-firefox-add-on-compiler/ for details.

Q. What happens when a new version of Firefox or Internet Explorer is released?

A. Although I have faith in the Greasemonkey developers, there's no guarantee that this extension will work in future browser versions. If you're concerned about this, you might want to write your own Firefox extension instead.

Q. Are there limits to how much I can modify a page using Greasemonkey?

A. No—in fact, you can yank the entire content of the page's DOM out and replace it with HTML of your choosing using the innerHTML property. You'd have to do quite a bit of work to make something as useful as the original page, of course.

## Workshop

The workshop contains quiz questions and exercises to help you solidify your understanding of the material covered. Try to answer all questions before looking at the "Answers" section that follows.

### Quiz

- 1. Which of the following offers user scripting for Microsoft Internet Explorer?
  - a. Greasemonkey
  - b. Microsoft Live Scripting Toolbar
  - c. Trixie

- 2. Which of the following is not a valid Greasemonkey API function?
  - a. GM_log()
  - b. GM_alert()
  - c. GM_setValue()

- 3. Which is the correct @include directive to run a script on both www.google.com and google.com?
  - a. @include *.google.com
  - b. @include www.google.com.*
  - c. @include google.com

## Answers

- 1. c. Trixie is a user script add-on for Internet Explorer.
- 2. b. There is no GM_alert() method, although the standard alert() method will work in a user script.
- 3. a. Using @include *.google.com will run the script on any page on any site within the google.com domain.

## Exercises

- Modify the color-changing user script in Listing 23.2 to use different colors and add another style attribute—for example, use style.fontSize to change the font size.
- The color-changing example works on paragraphs, but text often appears in other places, such as bullet lists. Modify Listing 23.2 to make the changes to <li> tags and paragraphs.
- Currently, the macro example in the Try It Yourself section only works on text inputs that use <textarea> tags. Modify the script in Listing 23.3 to work on <input> tags also. (You'll need to add a second call getElementsByTagName() and a loop to add the event handlers.)

## CHAPTER 24

### AJAX: Remote Scripting

Remote scripting, also known as AJAX (Asynchronous JavaScript and XML), is a browser feature that enables JavaScript to escape its client-side boundaries and work with files on a web server or with server-side programs. In this chapter, you'll learn how AJAX works and create two working examples.

### Introducing AJAX

Traditionally, one of the major limitations of JavaScript is that it couldn't communicate with a web server because it is a client-side technology—it stays within the browser. For example, you could create a game in JavaScript, but keeping a list of high scores stored on a server would require submitting a page to a server-side form, which JavaScript could not do (because it wasn't meant to do that).

Speaking purely about user interactions, one of the limitations of web pages in general was that getting data from the user to the server, or from the server to the user, generally required a new page to be loaded or displayed. But in 2011, you likely run across websites every day that enable you to interact with content without loading a new page every time you click or submit a button.

AJAX is the answer to both of these problems. AJAX refers to JavaScript's capability to use a built-in object, XMLHttpRequest, to communicate with a web server without submitting a form or loading a page. This object is supported by Internet Explorer, Firefox, Chrome, and all other modern browsers.

Although the term AJAX was coined in 2005, XMLHttpRequest has been supported by browsers for years—it was developed by Microsoft and first appeared in Internet Explorer 5. Nonetheless, it has only recently become a

### NOTE
The term AJAX first appeared in an online article by Jesse James Garrett of Adaptive Path on February 18, 2005. It still appears here: http://www.adaptivepath.com/ideas/essays/archives/000389.php

popular way of developing applications because browsers that support it have become more common. Another name for this technique is remote scripting.

### WHAT YOU'LL LEARN IN THIS CHAPTER:

- How AJAX enables JavaScript to communicate with server-side programs and files
- Using the XMLHttpRequest object's properties and methods
- Creating your own AJAX library
- Using AJAX to read data from an XML file
- Debugging AJAX applications
- Using AJAX to communicate with a PHP program

### The JavaScript Client (Front End)

JavaScript traditionally only has one way of communicating with a server—submitting a form. Remote scripting allows for much more versatile communication with the server. The A in AJAX stands for asynchronous, which means that the browser (and the user) isn’t left hanging while waiting for the server to respond. Here’s how a typical AJAX request works:

- 1. The script creates an XMLHttpRequest object and sends it to the web server. The script can continue after sending the request.
- 2. The server responds by sending the contents of a file or the output of a server-side program.
- 3. When the response arrives from the server, a JavaScript function is triggered to act on the data.
- 4. Because the goal is a more responsive user interface, the script usually displays the data from the server using the DOM, eliminating the need for a page refresh.

In practice, this happens quickly, but even with a slow server, it can still work. Also, because the requests are asynchronous, more than one can be in progress at a time.

### The Server-Side Script (Back End)

The part of an application that resides on the web server is known as the back end. The simplest back end is a static file on the server—JavaScript can request the file with XMLHttpRequest, and then read and act on its contents. More commonly, the back end is a server-side program running in a language such as PHP, Perl, or Ruby.

JavaScript can send data to a server-side program using GET or POST methods, the same two ways an HTML form works. In a GET request, the data is encoded in the URL that loads the program. In a POST request, it is sent separately and can contain more data.
