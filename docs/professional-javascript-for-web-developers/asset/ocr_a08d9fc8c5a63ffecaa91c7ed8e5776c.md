to prevent the browser from responding in its default manner; the purpose of throwing an error is to provide information about why an error occurred.

# The error Event

Any error that is not handled by a try-catch causes the error event to fire on the window object. This event was one of the first supported by web browsers, and its format has remained intact for backwards compatibility in Internet Explorer, Firefox, and Chrome. (The error event is not supported in Opera or Safari.) An onerror event handler doesn't create an event object in any browser, instead, it receives three arguments: the error message, the URL on which the error occurred, and the line number. In most cases, only the error message is relevant since the URL is the same as the location of the document, and the line number could be for inline JavaScript or code in external files. The onerror event handler needs to be assigned using the DOM Level 0 technique shown here, since it doesn't follow the DOM Level 2 Events standard format:

```
window.onerror = function(message, url, line) {
    alert(message);
};
```

When any error occurs, whether browser-generated or not, the error event fires, and this event handler executes. Then, the default browser behavior takes over, displaying the error message as it would normally. You can prevent the default browser error reporting by returning false, as shown here:

```
window.onerror = function(message, url, line) {
    alert(message);
    return false;
};
```

OnErrorExample01.htm

By returning false, this function effectively becomes a try-catch statement for the entire document, capturing all unhandled runtime errors. This event handler is the last line of defense against errors being reported by the browser and, ideally, should never have to be used. Proper usage of the try-catch statement means that no errors reach the browser level and, therefore, should never fire the error event.

> There is a significant difference between the way browsers handle errors using this event. When the error event occurs in Internet Explorer, normal code execution continues; all variables and data are retained and remain accessible from within the onerror event handler. In Firefox, however, normal code execution ends, and all variables and data that existed prior to the error occurring are destroyed, making it difficult to truly evaluate the error.