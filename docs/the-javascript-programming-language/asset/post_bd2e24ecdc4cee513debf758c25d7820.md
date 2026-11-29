
http://www.mozilla.org/docs/dom, and finally the authoritative standard defined by the World Wide Web Consortium (W3C) at http://www.w3.org/DOM. Most of these sites have a search function or outline that is based on the actual object, function, and property names within the DOM, such as the handful just listed.

We're ready to start working with our new playground page. The key to reaching the element (tag) that you want is to use getElementById. But, as they say, with this power comes a responsibility. The HTML source must make sure that the elements you'll want have IDs assigned to them in the first place. This is a key aspect of the HTML-JavaScript symbiosis: For JavaScript to get to (and manipulate) the web page easily, the web page must be marked up with identifiers for the tags that the scripts will care about.

It's easy to spot the IDs in a web page. While viewing our new page in a browser, select that browser's View Source, Page Source, or a similarly named command. This opens a new window showing the HTML code for the web page. Every tag with an id attribute (e.g., <p id="description">) is an element that you can reach using getElementById.

Take a moment to get to know the ID'ed tags in the page, and then type in this script:

```javascript
// Grab the elements that we need.
var input1 = document.getElementById("input1");
var input2 = document.getElementById("input2");
var status = document.getElementById("status");

// Read the required values.
var number1 = parseFloat(input1.value);
var number2 = parseFloat(input2.value);

// Write the result.
status.innerHTML = number1 + " + " + number2 + " = " + (number1 + number2);
```

You've just written a simple adder! The script grabs the input1 and input2 text fields from the page, converts the text within those fields (their value property) into numbers via the built-in parseFloat function, and adds the resulting numbers together. While addition itself may be trivial, this script is meant to show you how judicious assignment of IDs to HTML elements makes it extremely easy, with the help of getElementById, to access and modify the content of a web page—including content that solicits user input, such as the input fields.

- 2. Of course, the correctness of this adder is subject to the correctness of JavaScript arithmetic in general, as discussed in Chapter 2.

Of course, the labeling and information on the page doesn't really say "adder," so let's tweak the web page accordingly with this script:

```javascript
document.getElementById("header").innerHTML =
    "A Simple Dynamic HTML Adder";
document.getElementById("introduction").innerHTML =
    "This page adds two numbers.";
document.getElementById("instructions").innerHTML =
    "Type a number into each of the fields below. " +
    "Paste the addition script into the text area, " +
    "then click the <|Add|> button.";
document.getElementById("inputLabel1").innerHTML = "Addend 1";
document.getElementById("inputLabel2").innerHTML = "Addend 2";
document.getElementById("status").innerHTML = " = ";
document.getElementById("runButton").value = "Add 'Em";
// Make everything else invisible.
var idsToHide = [ "checkBox", "checkLabel", "rock2", "rock3" ];
for (var index = 0; index < idsToHide.length; index++) {
    document.getElementById(idsToHide[index]).style.display = "none";
}
// A final reminder that we need the separate adder script
alert("Don't forget to paste/type in the adder script!");
```

Once this script is run, replace it with the pure addition script. Note how the changes "stick" for as long as you don't refresh the page. The JavaScript objects that you've manipulated stay with the page until a new one is read into the browser's window. Web pages bookend JavaScript's "life span." Objects, variables, functions, and everything else are all discarded when a web page is closed, refreshed, or replaced, to be taken over by whatever DOM/scripts/variables appear in the next page.

The following collection of one-liners shows how you aren't restricted to just text values or the innerHTML property; feel free to run just the ones that interest you the most. Sometimes a one-liner may affect more than one element. For example, selecting a radio button automatically de-selects another radio button. In addition, one of the lines has no immediate visible effect, but affects the behavior of some lines after it—can you identify this line?

```javascript
document.getElementById("input1").disabled = true;
document.getElementById("check1").disabled = true;
document.getElementById("check2").checked = true;
document.getElementById("Radio2").checked = true;
// the radio buttons are mutually exclusive
document.getElementById("Radio4").checked = true;
document.getElementById("password").value = "swordfish";
document.getElementById("password").readOnly = true;
document.getElementById("category").selectedIndex = 2;
document.getElementById("category").style["vertical-align"] = "bottom";
document.getElementById("wonder").multiple = true;
document.getElementById("wonder").style.float = "right";
document.getElementById("wonder").options[1].selected = true;
document.getElementById("wonder").options[3].selected = true;
document.getElementById("status").style.border = "medium outset #0f0";
document.getElementById("status").style["text-align"] = "right";
```

You may have noticed that properties that are purely visual—those affecting only the *appearance* of an HTML element (e.g., color, fonts, borders, margins, visibility), and not its data or behavior (e.g., checked/unchecked, enabled/disabled)—are reached through an intermediary style property. These properties pertain to a distinct standard called *Cascading Style Sheets (CSS)*. Unfortunately, CSS by itself is a whole additional ball of wax, and so is beyond the scope of this book. For now, you can get by in terms of learning it by just making sure to include “CSS” as a search term when looking for information about a web content property that pertains only to appearance. The authoritative CSS home page is http://www.w3.org/Style/CSS.

Before moving on, take a moment to appreciate that there truly is a seemingly endless number of objects and properties within the DOM. One way to gain proficiency with these things is to find what is available (via books and online references) and experiment by manipulating these properties on some page with known content and IDs, such as our playground page. It’s safe to change, add, and delete things as much as you like, because everything you do dynamically goes quietly away once you close the window or visit another website.

### 5.2.3 Events

Now that you’ve seen how scripts can read, write, and otherwise have total control over the content of a web page, a chicken-and-egg question may have emerged in your mind: Who runs the scripts? With the scratch pages so far, you write up the code and then click *Run*. In practice, of course, that’s not how it’s done. Scripts just “happen.” This section discusses precisely how these scripts happen, using HTML/JavaScript’s event mechanism.

An *event* is a term for something that may happen during the life of a program, outside of the code that is currently being executed. If a program cares about a particular event—for example, it may need to respond to mouse clicks—then an *event handler* is set up for that event. The handler is nothing fancy; it is simply a function. What distinguishes event handlers from other functions are that, once set up, they are called “*automatically*”^3 when an event takes place.

- 3. Yes, you guessed it—there’s more to this topic than can be said within the scope of this book.

Most of the time, events refer to actions performed by a user. For example, mouse activity triggers “mouse events,” keyboard actions trigger “key events,” and so on. If you think about it, such user activity is, indeed, a good fit for events: Users can move or click the mouse at any time, press keys at any time, or do anything else at any time. Thus the only way for your program to respond to such activities is through an event handler. There *are* non-user-triggered events, though; you’ll read about a particularly useful one in Section 5.3. But for now, let’s stick with things that a user might do.

The page `http://javascript.cs.lmu.edu/playground` does not, by default, handle any events in a custom way. Let’s add a trivial event handler just to get things started:

```javascript
document.getElementById("header").onclick = function() { alert(this.innerHTML); };
```

When you run this script, nothing will seem to happen. Something *has* happened, however: The page has been told to handle *click* events on the page element whose ID is *header*. This element happens to be the large heading of the page—click on it now and see what happens.

Simple, and perhaps not too useful. Here’s something that you are more likely to see “in the wild”: Again, type it into `http://javascript.cs.lmu.edu/playground` and then run the script.

```javascript
// Enables or disables the category drop-down menu.
var setCategoryEnabled = function(enabled) {
    // Recall that ! in JavaScript means "not."
    document.getElementById("category").disabled = !enabled;
};

// Enables or disables the category drop-down menu based on whether the "Check me" box is checked.
var handleCheckClick = function() {
    setCategoryEnabled(this.checked);
};

// Sync up the drop-down menu and the check box.
setCategoryEnabled(document.getElementById("check").checked);

// Set the event handler.
document.getElementById("check").onclick = handleCheckClick;
```
