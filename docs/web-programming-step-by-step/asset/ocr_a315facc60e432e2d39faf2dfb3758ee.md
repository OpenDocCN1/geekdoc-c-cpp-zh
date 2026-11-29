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

# Example 11.14 ZIP code initial JavaScript skeleton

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

# Example 11.15 ZIP code excluding keys outside 0-9 range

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

# Example 11.16 Allowing additional characters

(Side note: Even the above code has a slight problem. If you enter numbers using your numeric keypad, it won't work on some browsers because they return different key codes. Addressing that issue is beyond the scope of this section; Google about this issue if you are curious about fixing it.)