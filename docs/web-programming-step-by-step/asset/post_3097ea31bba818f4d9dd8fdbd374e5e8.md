
## Chapter Summary

- Unobtrusive JavaScript is a way of attaching event handlers without putting any JavaScript into the body of your HTML page, giving you much cleaner HTML code and a clear separation of content, presentation, and behavior.
- Web browsers provide six important global objects that you can access in your JavaScript code: document, window, location, navigator, screen, and history.
- Unobtrusive JavaScript is achieved by attaching event handlers in your JavaScript code inside a handler for the window.onload event.
- The Document Object Model (DOM) contains node objects representing elements, attributes, and text on the page. DOM objects have properties that mimic the corresponding attributes in the HTML, such as src and id.
- You can set styles of a DOM object by setting properties of its style object.
- DOM nodes are connected to each other in a treelike structure. You can traverse the structure of the DOM tree using node properties like firstChild and nextSibling.
- You can select and manipulate groups of DOM element nodes using methods such as document.getElementsByTagName and document.querySelectorAll.
- Nodes can be dynamically created and added or removed from the page. Nodes are created with the document.createElement method.

## References

- Seven Rules of Unobtrusive JavaScript:
  - http://icant.co.uk/articles/seven-rules-of-unobtrusive-javascript/
- Mozilla DOM reference, window: https://developer.mozilla.org/en/DOM/window:
- W3Schools DOM tutorial: http://www.w3schools.com/htmldom/
- W3Schools, DOM node reference: http://www.w3schools.com/dom/dom_node.asp
- Quirksmode DOM tutorial: http://www.quirksmode.org/dom/intro.html
- Quirksmode on the this keyword: http://www.quirksmode.org/js/this.html
- Ryan's DOM tutorial:
  - http://www.pagesource.com/dhtml/ryan/part4-1.html
- GUIStuff, DOM Modifications:
  - http://www.guistuff.com/javascript/js_dom_a2.html

## Chapter 10 The Prototype and Scriptaculous Libraries

![](img/b9238616310716971170a44e5b96fc70_396_0.png)

### Introduction

In this chapter we will explore two useful libraries that make JavaScript programming easier and introduce powerful new features.

First we discuss Prototype (available at http://prototypejs.org/), a powerful library that includes many useful additions to JavaScript to make the language more pleasant to use. Prototype adds lots of features to the JavaScript language as well as improving the DOM and event-driven programming. It will assist us in writing powerful applications that are compatible with a number of web browsers.

Second, we discuss a library called Scriptaculous (http://script.aculo.us/) that augments Prototype to help you produce complex visual effects and animations on your pages.

| Chapter Outline |
| :--- |
| 10.1 Prototype |
| 10.1.1 Introduction to Prototype |
| 10.1.2 Language Improvements |
| 10.1.3 Prototype and the DOM |
| 10.1.4 Accessing Styles |
| 10.1.5 Traversing the DOM |
| 10.2 Scriptaculous |
| 10.2.1 Visual Effects |
| 10.2.2 Drag-and-Drop |
| 10.2.3 Controls and Sounds |

### 10.1 Prototype

JavaScript is a powerful language, but the language and the DOM have many flaws and can be clunky to use. There are a number of objects and methods that would be very useful, but do not exist in the ECMA Standard. In addition, the same code doesn't always work the same way in every browser. Code that works great in Firefox, Safari, and others will fail in IE and vice versa. Many web developers work around these problems with hacks, testing explicitly for what browser is being used and using different code in each case.

Many groups have tried to work around these problems by creating standard libraries of functionality to add to your JavaScript programs. Some of the most popular libraries include jQuery, Dojo, MooTools, Scriptaculous, and Prototype. All of these libraries extend JavaScript to more easily walk the DOM, respond to events, and handle browser compatibility.

In some sense, jQuery has won the JavaScript library war; it is the world's most popular JavaScript library in use today. But the authors find its syntax and style too drastic a departure from typical JavaScript coding patterns. We prefer Prototype, a more subtle and gentle library that seeks to augment JavaScript rather than to reinvent it. Prototype's syntax and general feel are closer to traditional JavaScript. Prototype also holds solid alliances within the web development community, and it is the foundation for Scriptaculous, another free JavaScript library that allows the web programmer to spice up their web page with neat visual effects.

#### 10.1.1 Introduction to Prototype

Prototype adds many useful features to JavaScript. Prototype's primary features are the following:

- Additional methods for common objects such as `String`, `Array`, `Number`, and `Object`.
- Extensions to the DOM.
- Improvements for event handling and event-driven programming.
- Cross-browser compatibility fixes.
- Easier object-oriented programming and class creation.
- Ajax programming utilities (which we'll see in the next chapter).

The Prototype library is implemented in a large .js file. Just like any other JavaScript file, you must link to Prototype in your web page. But first you must download the Prototype library to your own computer or web server by going to the Prototype home page, http://prototypejs.org/. Assuming that you download the Prototype library to a file named prototype.js and save the file in the same folder as your web page, the code to include Prototype in your page would look like that shown in Example 10.1.

```
<script src="prototype.js" type="text/javascript"></script>
```

### Example 10.1 Link to Prototype library

That's it! Once the script loads into your page, you can use Prototype's features in your code. We are going to demonstrate a lot of the neat features that come with Prototype, but there is even more documentation and examples on the Prototype API Documentation web site found at: http://www.prototypejs.org/api Be sure to check it out!

### 10.1.2 Language Improvements

The following tables show some of the useful methods Prototype adds to various existing JavaScript objects. For example, numbers (integers and real numbers) are technically objects in JavaScript, and those objects have methods. Prototype adds several methods to numbers, many of which are similar to methods found in the Math class. Though some of these methods are equivalent to those found in the Math class, some users prefer the abbreviated syntax Prototype provides. The additional methods for converting an integer to a hexadecimal color part and to a padded string are also convenient. Table 10.1 lists the useful methods and Example 10.2 demonstrates their use.

| Method Name | Description |
| :--- | :--- |
| abs() | returns absolute value |
| ceil() | returns number rounded up to nearest integer |
| floor() | returns number rounded down to nearest integer |
| round() | returns number rounded up or down to nearest integer |
| toColorPart() | returns number as a 2-digit hex string, such as "7F" |
| toPaddedString(length) | returns number converted to a string with leading 0s; uses base-10 (decimal) unless base is specified |
| toPaddedString(length, base) | |

#### Table 10.1 Prototype's Number methods

```
var n = -42.1;
var k = 167.25;
n = n.round();      // -42
n = n.abs();        // 42
k = k.ceil();       // 168
var c = k.toColorPart(); // "a8"
var s = n.toPaddedString(5); // "00042"
```

### Example 10.2 Using Prototype's Number methods

Prototype adds several methods to array objects as shown in Table 10.2. Example 10.3 demonstrates the usage of several of these methods.

```
var a = [1, 2, 3, 3, 4, 5, 5, 5, 5];
a = a.without(5); // [1, 2, 3, 3, 4]
a.reverse(); // [4, 3, 3, 2, 1]
var index = a.indexOf(3); // 1
a = a.uniq(); // [4, 3, 2, 1]
```

### Example 10.3 Using Prototype's array methods

| Method Name | Description |
| :--- | :--- |
| clear() | removes all elements from an array |
| clone() | returns a copy of an array |
| compact() | returns a new version of the array but with no null / undefined values |
| first() | returns the array's first element (or undefined if the array is empty) |
| flatten() | converts a multi-dimensional array into a 1-D array and returns it |
| indexOf(value) | returns index of first occurrence of the given value, or -1 if not found |
| inspect() | returns a string representing the array, such as "[10, 20, 30]" |
| intersect(array) | returns a new array containing all elements found in both arrays |
| last() | returns the array's last element (or undefined if the array is empty) |
| lastIndexOf(value) | returns index of last occurrence of the given value, or -1 if not found |
| reverse() | places the elements of the array into the opposite order; if false is passed for optional parameter inline, returns a reversed copy of this array |
| uniq() | returns a new array the same as this one but with all duplicates removed |
| without(value) | returns a new array the same as this one but with all occurrences of the given value removed |

Prototype also adds methods to strings, many of which are listed in Table 10.3. Example 10.4 uses several of the methods. Notice that like the Number methods, these methods return a new string object value rather than modifying the string upon which it was called. If you want to modify the value of an existing string variable, you must reassign it.

```
var s = " Jessica ";
s = s.times(3); // " Jessica Jessica Jessica "
s = s.strip(); // "Jessica Jessica Jessica"
if (s.endsWith("ica") && s.include("Jess")) {
    s = s.truncate(7); // "Jess..."
}
var a = s.toArray(); // ["J", "e", "s", "s", ".", ".", ".", "."]
```

### Example 10.4 Using Prototype's String methods
