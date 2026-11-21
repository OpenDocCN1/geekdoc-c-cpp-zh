| Method | Description |
|---|---|
| getDate(), setDate() | Used to get/set the day of the month. |
| getDay() | Returns the day of the week as a number (0 as Sunday to 6 as Saturday) for the given date/time. |
| getFullYear(), setFullYear() | Used to get/set the year. |
| getHour(), setHours() | Used to get/set the hour (0–23) of the given date/time. |
| getMilliseconds(), setMilliseconds() | Used to get/set the milliseconds portion of the given date and time. |
| getMinutes(), setMinutes() | Used to get/set the minutes for the given date and time. |
| getMonth(), setMonth() | Used to return the month (0–11) for the given date and time. |
| getSeconds(), setSeconds() | Used to return the second (0–59) for the given date and time. |
| getTime(), setTime() | Used to get/set the time. |
| getTimezoneOffset() | Returns the time zone offset for a locale. |
| toDateString() | Returns the given date in a readable format. |
| toTimeString() | Returns the given time in a readable format. |
| toString() | Returns a string for the given Date. |

TABLE 18.4 The JavaScript Date Object

The RegExp object is used to creating and executing regular expressions with JavaScript. These expressions help with pattern-matching and doing search and replace functions on text. For example, you can write a regular expression to determine if a given string matches a valid email address. RegExp uses its own notation for describing patterns. This is a specialized notation of its own. Therefore, we do not cover it here. However, there are many good regular expression references available on the Web.

# Working with the Browser Object Model (BOM)

One of the key purposes of JavaScript is to work with the BOM and the DOM. You use these objects to change your application inside the user's browser. This includes manipulating look and feel, navigating to other pages, modifying content on the page, and more. Let's start by looking at what you can do with the BOM.

The browser object model is a model of the current browser or tab in which your page is running. You access this model using the object window. This object gives you access to many of the features of the actual browser. For example, the JavaScript code window.print(); will launch the browser's print dialog from your page. There are many such methods and properties of window—too many to list them all here. However, the following walks you through a few examples of using window in various scenarios.

# Alert the User

You may have noticed that we've used the alert method a few times already in this chapter. This method allows you to display text to the screen. This can often be helpful when you're debugging JavaScript. The alert method is off the window object. You send an alert dialog as follows.

Click here to view code image

```
window.alert('Hello World');
```