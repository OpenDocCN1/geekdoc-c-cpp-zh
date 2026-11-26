
### LISTING 16.2 The HTML Document for the Sorting Example

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Array Sorting Example</title>
<script type="text/javascript" src="sort.js"></script>
</head>
<body>
<h1>Sorting String Arrays</h1>
<p>Enter two or more names in the field below,
and the sorted list of names will appear in the
text area.</p>
<form name="theform">
Name:
<input type="text" name="newname" size="20" />
<input type="button" name="addname" value="Add"
onclick="SortNames();" />
<br />
<h2>Sorted Names</h2>
<textarea cols="60" rows="10" name="sorted">
The sorted names will appear here.
</textarea>
</form>
</body>
</html>
```

Because the script will be in a separate document, the <script> tag in the header of this document uses the src attribute to include a JavaScript file called sort.js. You will create this file next.

This document defines a form named theform, a text field named newname, an addname button, and a text area named sorted. Your script will use these form fields as its user interface.

Listing 16.3 provides the JavaScript necessary for the sorting process.

### LISTING 16.3 The JavaScript File for the Sorting Example

```
// initialize the counter and the array
var numnames=0;
var names = new Array();
function SortNames() {
    // Get the name from the text field
```

### TRY IT YOURSELF Sorting and Displaying Names continued

### LISTING 16.3 Continued

```
document.theform.newname.value;
// Add the name to the array
names[numnames]=theName;
// Increment the counter
numnames++;
// Sort the array
names.sort();
document.theform.sorted.value=names.join('\n');
}
```

The script begins by defining two variables with the var keyword: numnames will be a counter that increments as each name is added, and the names array will store the names.

When you type a name into the text field and click the button, the onclick event handler calls the SortNames function. This function stores the text field value in a variable, theName, and then adds the name to the names array using numnames as the index. It then increments numnames to prepare for the next name.

The final section of the script sorts the names and displays them. First, the sort() method is used to sort the names array. Next, the join() method is used to combine the names, separate them with line breaks, and display them in the text area.

To test the script, save it as sort.js, and then load the sort.html file you created previously into a browser. You can then add some names and test the script. Figure 16.2 shows the result after sorting several names.

### FIGURE 16.2 The output of the name-sorting example.

![](img/3870a92c21cd6c467f898ec70773caaf_350_0.png)

## Summary

During this chapter, you’ve focused on variables and how JavaScript handles them. You’ve learned how to name variables, how to declare them, and the differences between local and global variables. You also explored the data types supported by JavaScript and how to convert between them.

You also learned about JavaScript’s more complex variables, strings, and arrays and looked at the features that enable you to perform operations on them, such as converting strings to uppercase or sorting arrays.

In the next chapter, you’ll continue your foundational JavaScript education by learning more about two additional key features: functions and objects.

## Q&A

**Q.** What is the importance of the var keyword? Should I always use it to declare variables?

**A.** You only need to use var to define a local variable in a function. However, if you’re unsure at all, it’s always safe to use var. Using it consistently will help you keep your scripts organized and error free.

**Q.** Is there any reason I would want to use the var keyword to create a local variable with the same name as a global one?

**A.** Not on purpose. The main reason to use var is to avoid conflicts with global variables you might not know about. For example, you might add a global variable in the future, or you might add another script to the page that uses a similar variable name. This is more of an issue with large, complex scripts.

**Q.** What good are Boolean variables?

**A.** Often in scripts, you’ll need a variable to indicate whether something has happened—for example, whether a phone number the user has entered is in the right format. Boolean variables are ideal for this; they’re also useful in working with conditions, as you’ll see in Chapter 18.

**Q.** Can I store other types of data in an array? For example, can I have an array of dates?

**A.** Absolutely. JavaScript enables you to store any data type in an array.

**Q.** What about two-dimensional arrays?

**A.** These are arrays with two indexes (such as columns and rows). JavaScript does not directly support this type of array, but you can use objects to achieve the same effect. You will learn more about objects in the next chapter.

## Workshop

The workshop contains quiz questions and exercises to help you solidify your understanding of the material covered. Try to answer all questions before looking at the “Answers” section that follows.

## Quiz

1. Which of the following is *not* a valid JavaScript variable name?
- a. 2names
- b. first_and_last_names
- c. FirstAndLast

2. If the statement var fig=2 appears in a function, which type of variable does it declare?
- a. A global variable
- b. A local variable
- c. A constant variable

3. If the string test contains the value The eagle has landed., what would be the value of test.length?
- a. 4
- b. 21
- c. The

4. Using the same example string, which of these statements would return the word eagle?
- a. test.substring(4,9)
- b. test.substring(5,9)
- c. test.substring('eagle')

5. What will be the result of the JavaScript expression 31 + " angry polar bears"?
- a. An error message
- b. 32
- c. "31 angry polar bears"

## Answers

- 1. a. 2names is an invalid JavaScript variable name because it begins with a number. The others are valid, although they're probably not ideal choices for names.

- 2. b. Because the variable is declared in a function, it is a local variable. The var keyword ensures that a local variable is created.

- 3. b. The length of the string is 21 characters.

- 4. a. The correct statement is test.substring(4, 9). Remember that the indexes start with 0 and that the second index is noninclusive.

- 5. c. JavaScript converts the whole expression to the string "31 angry polar bears". (No offense to polar bears, who are seldom angry and rarely seen in groups this large.)

## Exercises

- Modify the sorting example in Listing 16.3 to convert the names to all uppercase before sorting and displaying them.

- Modify Listing 16.3 to display a numbered list of names in the text area.

## CHAPTER 17

### Using JavaScript Functions and Objects

In this chapter, you'll learn about two more key JavaScript concepts that you'll use throughout the rest of this book. First, you'll learn the details of using functions, which enable you to group any number of statements into a block. This is useful for repeating sections of code, and you can also create functions that accept parameters and return values for later use.

Whereas functions enable you to group sections of code, objects enable you to group data—you can use them to combine related data items and functions for working with the data. You'll learn how to define and use objects and their methods and will work specifically with two useful built-in objects, Math and Date.

### Using Functions

The scripts you've seen so far are simple lists of instructions. The browser begins with the first statement after the `<script>` tag and follows each instruction in order until it reaches the closing `</script>` tag (or encounters an error).

Although this is a straightforward approach for short scripts, it can be confusing to read a longer script written in this fashion. To make it easier for you to organize your scripts, JavaScript supports functions, which you learned about in Chapter 14, “Getting Started with JavaScript Programming.” In this section, you will learn how to define and use JavaScript functions.

### Defining a Function

Functions are groups of JavaScript statements that can be treated as a single unit. To use a function, you must first define it. Here is a simple example of a function definition:

### WHAT YOU'LL LEARN IN THIS CHAPTER:

- How to define and call functions
- How to return values from functions
- How to define custom objects
- How to use object properties and values
- How to define and use object methods
- How to use objects to store data and related functions
- How to use the Math object's methods
- How to use with to work with objects
- How to use the Date object to work with dates
