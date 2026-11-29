
be the keyCode for the uppercase version of a character, regardless of whether the Shift key is being held down. Note that we check for an uppercase "C" in our code.

```
window.onload = function() {
$("words").observe("keydown", wordsKeyDown);
};

function wordsKeyDown(event) {
var letter = String.fromCharCode(event.keyCode));
if (letter == "C") {
alert("C is for cookie. That's good enough for me!");
}
}
```

### Example 11.11 Detecting a specific character

Sometimes you specifically want to look for a non-alphanumeric character such as an arrow key or the Escape key. Normally you have to do this by looking up the ASCII value for said key and testing whether the event's `keyCode` equals that number. But Prototype provides several useful constants in its global Event (capital E) object that correspond to the ASCII values of various special characters. These constants are shown in Table 11.9.

| KEY_BACKSPACE | KEY_DELETE | KEY_DOWN | KEY_END | KEY_ESC |
| :--- | :--- | :--- | :--- | :--- |
| KEY_HOME | KEY_INSERT | KEY_LEFT | KEY_PAGEDOWN | KEY_PAGEUP |
| KEY_RETURN | KEY_RIGHT | KEY_TAB | KEY_UP | |

### Table 11.9 Prototype's key code constants (part of Event object)

Example 11.12 demonstrates using one of these key constants. When the Escape key is pressed, the contents of the text box are cleared.

```
function textBoxKeyDown(event) {
if (event.keyCode == Event.KEY_ESC) {
this.clear(); // clear text when Esc is pressed
}
}
```

### Example 11.12 Using Prototype's key code constants

### Example Program: Valid ZIP Code

Suppose our page has a form that lets the user type in a ZIP code, and that we'd like to make sure the user types only numbers into the ZIP code box. Example 11.13 shows the initial HTML.

```
<form action="http://webster.cs.washington.edu/params.php" method="get">
ZIP code:
<input id="zip" type="text" size="5" maxlength="5" />
</form>
```

### Example 11.13 ZIP code HTML code

We'll need to detect key press events so that we can filter out any unwanted (non-numeric) characters typed into the text box. Example 11.14 shows the initial setup of the JavaScript code.

```
window.onload = function() {
    $("zip").observe("keydown", zipKeyDown);
}
```

```
// Called when a key is pressed on the zip code field.
// Disallows non-numeric characters from being typed.
function zipKeyDown(event) {
...
}
```

### Example 11.14 ZIP code initial JavaScript skeleton

Every time a key is pressed, we should look at the keyCode of the event and see whether or not it was a number that was typed. But how do we detect numbers? There are ten key codes we'd like to allow: Those of "0", "1", "2", ..., and "9". Keep in mind that the ASCII key code for "0" is not 0; it's actually 48. We could look up the ASCII key codes for the numbers 0-9, but instead we can just ask JavaScript what they are by calling the charCodeAt method on the strings "0" and "9" to find the range of values we want to allow. If the event's keyCode is outside this range, we don't want that key. The way to disallow a key from being typed into the text box is to call Prototype's stop method on the event object. Example 11.15 shows the code to achieve this.

```
function zipKeyDown(event) {
    var zero = "0".charCodeAt(0);
    var nine = "9".charCodeAt(0);
    if (event.keyCode < zero || event.keyCode > nine ) {
        event.stop();
    }
}
```

ZIP code: 85704

### Example 11.15 ZIP code excluding keys outside 0-9 range

One problem with our code is that it disallows ALL key presses other than the numbers 0-9. For example the user can't even erase a mistyped number by typing Backspace because we disallow all non-numeric keys. One workaround for this problem is to create a list of other allowed keys in an array and test whether the user's key is found in that array. Example 11.16 shows this code.

```
var ALLOWED = [ Event.KEY_BACKSPACE, Event.KEY_LEFT, Event.KEY_RIGHT ];
...
function zipKeyDown(event) {
    var zero = "0".charCodeAt(0);
    var nine = "9".charCodeAt(0);
    if ((event.keyCode < zero || event.keyCode > nine ) &&
        ALLOWED.indexOf(event.keyCode) < 0) {
        event.stop();
    }
}
```

### Example 11.16 Allowing additional characters

(Side note: Even the above code has a slight problem. If you enter numbers using your numeric keypad, it won't work on some browsers because they return different key codes. Addressing that issue is beyond the scope of this section; Google about this issue if you are curious about fixing it.)

## 11.1.4 Form Events

There are several JavaScript events related to forms and form controls, shown in Table 11.10. The main purpose of handling form events is to detect when the user is about to submit a form and perform some important action before the form data is sent to the server. For example, you might want to reformat the information the user typed before sending it, to remove unwanted characters or correct spelling and capitalization. Another use is to abort the submitting of a form if the data typed into the page is invalid.

| Event Name | Occurs When... |
| :--- | :--- |
| change | the value of a control (e.g., select box) changes |
| reset | the form is being reset |
| submit | the form is being submitted |

Table 11.10 Form events

You attach the submit or reset event handlers to the form itself, not to any particular control inside the form.

You may wonder why these events exist when we already have the click event. Why not just listen for clicks on the specific form controls of interest? The answer is that a form can have more than one way to submit itself, such as multiple submit buttons or by pressing Enter on a text box. Using a submit event handler makes sure that no matter how the user attempts to submit the data, our code will catch the event and respond accordingly.

### Example Program: Valid ZIP Code Revisited

Let's revisit our previous example with the ZIP code box. We already wrote code to ensure that only digits are typed into the box. And the user is prevented from typing too many digits because the maxlength attribute of the text box element is set to 5. But what if the user types too few characters? Let's block the form from being submitted by handling its submit event. If not enough digits are typed, we'll stop the form submit, light up the input box in red, and show a text error message.

Example 11.17 shows the revised HTML code for the form. We have given the form element an id so that we can access it in our JavaScript code, and we have inserted a submit button and an initially empty span called ziperror where we'll insert any error messages that we want to show to the user.

```
<form id="zipform" action="http://webster.cs.washington.edu/params.php"
method="get">
ZIP code:
<input id="zip" type="text" size="5" maxlength="5" />
<span id="ziperror"></span> <br />
<input type="submit" />
</form>
```

![](img/b9238616310716971170a44e5b96fc70_439_0.png)

### Example 11.17 ZIP code revised HTML code

When the ZIP code is invalid and the user tries to submit, we want it to light up in red with yellow text. In Example 11.18 we define a CSS class for bad form data that contains these style properties. Later in our JavaScript code we'll attach that class to the zip text box if necessary.

```
/* CSS code for ZIP code example */
.badFormdata {
    background-color: #FF6666;
    color: yellow;
}
```

### Example 11.18 ZIP code CSS code

Now we are ready to revise the JavaScript code for the page. This program already has a window.onload handler to attach a handler for keydown events on the zip text box. We can add a second handler that listens for submit events on the zipform, as shown in Example 11.19.

```
window.onload = function() {
    $("zip").observe("keydown", zipKeyDown);
    $("zipform").observe("submit", zipFormSubmit);
};
```

### Example 11.19 Handler for form submit events

The zipFormSubmit function will check to see whether the zip box's text length is exactly 5. If not, we'll do three things: Show an error message in the ziperror span, set the zip box to use the class badformdata to make the text yellow and the background red, and stop the event to prevent the form from submitting. Example 11.20 shows the complete code for the function and the appearance in the browser when a bad ZIP code has been entered.

```
// Called when the user tries to submit the form.
function zipFormSubmit(event) {
    if ($("zip").value.length != 5) {
        // bad ZIP code; stop form from submitting and show error msg
        $("ziperror").innerHTML = "ZIP code must be 5 characters.";
        $("zip").addClassName("badformdata");
        event.stop();
    }
}
```

![](img/b9238616310716971170a44e5b96fc70_440_0.png)

### Example 11.20 Form submit event handler

The change event is used to detect when a form control's state changes. This has several uses. The most common place we use this event is to detect when a select box's selected element changes. You attach a change handler to the select box itself (not to each option inside it). This works much better than trying to use a click handler on each option to detect changes. Example 11.21 demonstrates this event. If the select box changes to select "Toyota", the Hybrid option enables.

The change event also occurs when the text changes in a textarea or in an input element with a type of text. The text is defined to have "changed" when the user presses Enter when the keyboard focus leaves the element. The idea is that not every keystroke will result in a change event, but when the user is "finished" typing the new value, the event will occur. This will be useful for us in an upcoming case study example.
