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

# Example 11.11 Detecting a specific character

Sometimes you specifically want to look for a non-alphanumeric character such as an arrow key or the Escape key. Normally you have to do this by looking up the ASCII value for said key and testing whether the event's `keyCode` equals that number. But Prototype provides several useful constants in its global Event (capital E) object that correspond to the ASCII values of various special characters. These constants are shown in Table 11.9.

| KEY_BACKSPACE | KEY_DELETE | KEY_DOWN | KEY_END | KEY_ESC |
| :--- | :--- | :--- | :--- | :--- |
| KEY_HOME | KEY_INSERT | KEY_LEFT | KEY_PAGEDOWN | KEY_PAGEUP |
| KEY_RETURN | KEY_RIGHT | KEY_TAB | KEY_UP | |

# Table 11.9 Prototype's key code constants (part of Event object)

Example 11.12 demonstrates using one of these key constants. When the Escape key is pressed, the contents of the text box are cleared.

```
function textBoxKeyDown(event) {
if (event.keyCode == Event.KEY_ESC) {
this.clear(); // clear text when Esc is pressed
}
}
```

# Example 11.12 Using Prototype's key code constants

# Example Program: Valid ZIP Code

Suppose our page has a form that lets the user type in a ZIP code, and that we'd like to make sure the user types only numbers into the ZIP code box. Example 11.13 shows the initial HTML.

```
<form action="http://webster.cs.washington.edu/params.php" method="get">
ZIP code:
<input id="zip" type="text" size="5" maxlength="5" />
</form>
```

# Example 11.13 ZIP code HTML code

We'll need to detect key press events so that we can filter out any unwanted (non-numeric) characters typed into the text box. Example 11.14 shows the initial setup of the JavaScript code.