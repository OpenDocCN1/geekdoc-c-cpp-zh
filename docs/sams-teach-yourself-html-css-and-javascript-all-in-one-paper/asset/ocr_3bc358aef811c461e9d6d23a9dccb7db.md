JavaScript uses periods to separate object names and property names. For example, for a person object called Bob, the properties might include Bob.address and Bob.phone.

Objects can also include methods. These are functions that work with the object’s data. For example, our person object for the address book might include a display() method to display the person’s information. In JavaScript terminology, the statement Bob.display() would display Bob’s details.

Don’t worry if this sounds confusing—you’ll be exploring objects in much more detail later in this book. For now, you just need to know the basics. JavaScript supports three kinds of objects:

+   Built-in objects are built into the JavaScript language. You’ve already encountered one of these, Date, in Chapter 2, “Understanding HTML and XHTML Connections.” Other built-in objects include Array and String, which you’ll explore in Chapter 16, and Math, which is explained in Chapter 17.

+   DOM (Document Object Model) objects represent various components of the browser and the current HTML document. For example, the alert() function you used earlier in this chapter is actually a method of the window object. You’ll explore these in more detail in Chapter 15, “Working with the Document Object Model (DOM).”

+   Custom objects are objects you create yourself. For example, you could create a person object, as you mentioned earlier in this section.

# Conditionals

Although event handlers notify your script when something happens, you might want to check certain conditions yourself. For example, did the user enter a valid email address?

JavaScript supports conditional statements, which enable you to answer questions like this. A typical conditional uses the if statement, as in this example:

```
if (count==1) alert("The countdown has reached 1.");
```

This compares the variable count with the constant 1 and displays an alert message to the user if they are the same. You will use conditional statements like this in most of your scripts.

> NOTE The document.write function we discussed earlier this chapter is actually the write method of the document object, which you have seen several times already.

> NOTE You’ll learn more about conditionals in Chapter 18, “Controlling Flow with Conditions and Loops.”