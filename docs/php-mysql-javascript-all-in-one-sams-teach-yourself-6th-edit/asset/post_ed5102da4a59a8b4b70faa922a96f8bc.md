
```
<a href="#"
   onclick=document.images['large_photo'].src =
   'mariposa_large_1.jpg'>
<img
   style="border: 1px solid black; margin-right: 3px;"
   src="mariposa_small_1.jpg"
   alt="photo #1"/></a>
```

Figure 6.12 shows the same page, but not reloaded by the user. The slot for the large image is filled by a different image when the user clicks one of the other smaller images at the bottom of the page.

![](img/fd1a045802321d7c8ab685a617971216_186_0.png)

FIGURE 6.12
The large image is replaced when the user clicks a smaller image.

## Thinking Ahead to Developing HTML5 Applications

I'm not going to lie—there's a pretty big difference between a basic website built with HTML, CSS, and a little JavaScript, and comprehensive applications that use some of the advanced features of HTML5 and the latest JavaScript frameworks. But it's important to your understanding of HTML, the language of the Web, to have some idea of just how far you can extend it (it’s pretty far, as it turns out). Beyond basic markup, HTML5 extends to include APIs (application programming interfaces) for complex applications, beginning with the native integration of audio and video elements, as you learned in previous chapters, and going all the way to built-in offline storage mechanisms that allow full-blown applications to be accessed and run (and data stored on the client side) even without a network connection.

Although HTML5 is incredibly rich, the creation of highly interactive HTML5 websites and applications—including mobile applications—doesn’t happen in isolation. Interactivity comes when HTML5 is paired with a client-side language such as JavaScript, which then reaches back into the server and talks to a server-side language such as PHP (and others) through a persistent connection called a web socket. With this connection open and talking to some server-side code that is, for example, talking to a database or performing some calculation, the browser can relay a bundle of information that is additionally processed by JavaScript and finally rendered in HTML5. Be it a video game, a word processing program, or an email or Twitter client, just to name a few types of applications, the combination of the advanced features of HTML5 plus JavaScript really makes the opportunities limitless when it comes to application creation.

In this book, you’ll learn key features of technologies involved in HTML5 application creation, and the foundation you will have in standards-compliant HTML5, CSS3, JavaScript, and PHP development will serve you well once you think outside the box containing the lessons in this book.

## Summary

In this chapter, you learned about the differences between server-side scripting and client-side scripting, but mostly you learned a lot about the Document Object Model (DOM), which creates a hierarchy of web browser and document objects that you can access via JavaScript. You learned how you can use the document object to work with documents, and you used the history and location objects to control the current URL displayed in the browser.

Additionally, you learned the methods and properties you can use to manage DOM objects, and you created sample scripts to hide and show elements within a page, modify existing text, and add to existing text. You also learned how to use HTML and CSS to define a positioning container, and how you can use positioning properties dynamically with JavaScript.

By applying the knowledge you’ve gained here, you can use client-side scripting to make elements on a web page respond to user interactions. Although they are simple in their construction, these types of interactions are some of the basic JavaScript-based interactions that form the foundation of web applications.

## Q&A

Q. If I want to use the random-quote script from this lesson, but I want to have a library of a lot of quotes, do I have to put all the quotes in each page?

A. If you're working entirely on the client side, you can also put these quotes in a separate document and reference it in your code. This method will work as long as each item in the array is present in the browser in some way. However, you can begin to see a bit of a tipping point between something that can be on the client side and something that is better dealt with on the server side. If you have a true library of random quotations and only one is presented at any given time, it's probably best to store those items in a database table and use a little piece of server-side scripting to connect to that database, retrieve the text, and print it on the page.

Q. Can I avoid assigning an id attribute to every DOM object I want to handle with a script?

A. Yes, Although the scripts in this chapter typically use the id attribute for convenience, you can actually locate any object in the page by using combinations of node properties such as firstChild and nextSibling. However, keep in mind that any change you make to the HTML can change an element's place in the DOM hierarchy, so the id attribute is a reliable recommended way to handle this.

Q. Can I change history entries or prevent the user from using the Back and Forward buttons?

A. You can't change the history entries. Additionally, you can't prevent the use of the Back and Forward buttons, but you can use the location.replace() method to load a series of pages that don't appear in the history. There are a few tricks for preventing the Back button from working properly, but I don't recommend them—that's the sort of thing that gives JavaScript a bad reputation.

## Workshop

The Workshop contains quiz questions and activities to help you solidify your understanding of the material covered. Try to answer all questions before looking at the "Answers" section that follows.

## Quiz

- 1. What does the plus sign mean in the following context?

  document.write('This is a text string ' + 'that I have created.');

- 2. Which of the following DOM objects never has a parent node?

  A. body
  B. div
  C. document

- 3. Which of the following is the correct syntax to get the DOM object for a heading with the identifier heading1?

  A. `document.getElementById("heading1")`
  B. `document.getElementByID("heading1")`
  C. `document.getElementsById("heading1")`

## Answers

- 1. The plus sign (+) joins two strings together.
- 2. C. The document object is the root of the DOM object tree, and has no parent object.
- 3. A. `getElementById` has a lowercase `g` at the beginning and a lowercase `d` at the end, contrary to what you might know about normal English grammar. Additionally, the name includes Element (singular) rather than Elements (plural).

## Exercises

- Modify the Back and Forward example in Listing 6.3 to include a Reload button along with the Back and Forward buttons. (This button would trigger the `location.reload()` method.)
- Modify the positioning example in Listings 6.5 and 6.6 to move the square 1 pixel at a time rather than 30 at a time.
- Add a third check box to Listing 6.7 to allow the paragraph of text to be shown or hidden. You will need to add an `id` attribute to the `<p>` tag, add a check box to the form, and add the appropriate lines to the script.

This page intentionally left blank

## CHAPTER 7
## JavaScript Fundamentals:
## Variables, Strings, and Arrays

### What You'll Learn In This Chapter:

- How to name and declare variables
- How to choose whether to use local or global variables
- How to assign values to variables
- How to convert between different data types
- How to use variables and literals in expressions
- How strings are stored in String objects
- How to create and use String objects
- How to create and use arrays of numbers and strings

Now that you have learned some of the fundamentals of JavaScript and the DOM (not to mention a bit of PHP), it's time to dig into more details of the JavaScript language before moving forward to create interactive applications.

In this chapter, you'll learn three basic tools for storing data in JavaScript: variables, which are often used to store numbers or text but can also store complex data structures as well; arrays, which are data structures that hold multiple variables. Variables, strings, and arrays are not the most exciting elements of any programming language when described individually, but as you will see throughout this book, variables, strings, and arrays are fundamental to just about every bit of complex JavaScript that you'll develop—and for that matter, PHP as well.

### Using Variables

You've already used a few variables as you progressed through the initial chapters of this book. You probably can also figure out how to use a few more without any help from me. Nevertheless, there are some aspects of working with variables you haven't learned yet, and these are covered in the next few sections.
