# The HTML File

To try this example in a browser, you'll need an HTML file. We will keep the JavaScript code separate, so Listing 18.1 is the complete HTML file. Save it as timegreet.html, but don't load it into the browser until you've prepared the JavaScript file in the next section.

```
LISTING 18.1 The HTML File for the Time and Greeting Example
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Time Greeting Example/title>
</head>
<body>
<h1>Current Date and Time</h1>
<script type="text/javascript" src="timegreet.js" > </script>
</body>
</html>
```

# The JavaScript File

Listing 18.2 shows the complete JavaScript file for the time greeting example. This uses the built-in Date object functions to find the current date and store it in hours, mins, and secs variables. Next, document.write statements display the current time, and the if and else statements introduced earlier display an appropriate greeting.

```
LISTING 18.2 A Script to Display the Current Time and a Greeting
// Get the current date
now = new Date();
// Split into hours, minutes, seconds
hours = now.getHours();
mins = now.getMinutes();
secs = now.getSeconds();
// Display the time
document.write("<h2>");
document.write(hours + ":" + mins + ":" + secs);
document.write("</h2>");
// Display a greeting
document.write("<p>");
if (hours < 10) {
document.write("Good morning.");
} else if (hours >= 14 && hours <= 17) {
```