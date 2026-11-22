# The HTML File

To try this example in a browser, you'll need an HTML file. We will keep the JavaScript code separate, so Listing 8.8 is the complete HTML file. Save it as timegreet.html but don't load it into the browser until you've prepared the JavaScript file in the next section.

# LISTING 8.8 The HTML File for the Time and Greeting Example

```
<!DOCTYPE html>

<html lang="en">
<head>
<title>Time Greet Example</title>
</head>
<body>
<h1>Current Date and Time</h1>
<script type="text/javascript" src="timegreet.js" ></script>
</body>
</html>
```

# The JavaScript File

Listing 8.9 shows the complete JavaScript file for the time-greeting example. This uses the built-in Date object functions to find the current date and store it in hour_of_day, minute_of_hour, and seconds_of_minute variables. Next, document.write statements display the current time, and the if and else statements introduced earlier display an appropriate greeting.

# LISTING 8.9 A Script to Display the Current Time and a Greeting

```
// Get the current date
now = new Date();

// Deliniate hours, minutes, seconds
hour_of_day = now.getHours();
minute_of_hour = now.getMinutes();
seconds_of_minute = now.getSeconds();

// Display the time
document.write("<h2>");
document.write("hour_of_day + ":" + minute_of_hour +
":" + seconds_of_minute);
document.write("</h2>");

// Display a greeting
document.write("<p>");
if (hour_of_day < 10) {
```