# Logging Messages to a Console

Internet Explorer 8+, Firefox, Opera, Chrome, and Safari all have JavaScript consoles that can be used to view JavaScript errors. All three also allow you to write directly to the console from code. For this to work in Firefox 3.6 or earlier, you need to have Firebug installed (www.getfirebug.com), since it's the Firebug console that is used in Firefox. Internet Explorer 8+, Firefox, Chrome, Safari, and Opera 10.5 allow you to write to the JavaScript console via the console object, which has the following methods:

+   - error(message) — Logs an error message to the console
+   - info(message) — Logs an informational message to the console
+   - log(message) — Logs a general message to the console
+   - warn(message) — Logs a warning message to the console

In Internet Explorer 8, Firefox, Chrome, Safari, and Opera, the message display on the error console differs according to the method that was used to log the message. Error messages contain a red icon, whereas warnings contain a yellow icon. Console messages may be used, as in the following function:

```
function sum(num1, num2){
    console.log("Entering sum(), arguments are " + num1 + "," + num2);
    console.log("Before calculation");
    var result = num1 + num2;
    console.log("After calculation");
    console.log("Exiting sum()");
    return result;
}
```

As the sum() function is called, several messages are output to the JavaScript console to aid in debugging. The Safari JavaScript console can be opened via the Develop menu (discussed earlier); the Chrome JavaScript console is opened by clicking the “Control this page” button and selecting Developer JavaScript console (also discussed earlier); and the Firebug console is accessed by clicking the icon in the lower-right corner of the Firefox status bar. The Internet Explorer 8 console is part of the Developer Tools extension, which is available under the Tools menu; the console is on the Script tab.

Prior to version 10.5, Opera's JavaScript console was accessible only using the opera.postError() method. This method accepts a single argument, the message to write to the console, and is used as follows:

```
function sum(num1, num2){
    opera.postError("Entering sum(), arguments are " + num1 + "," + num2);
    opera.postError("Before calculation");
    var result = num1 + num2;
```