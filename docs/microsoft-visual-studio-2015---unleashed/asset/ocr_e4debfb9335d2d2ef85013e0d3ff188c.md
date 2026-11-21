**Note**
This code can be found in the download for the book in the JavaScriptSamples project, VsUnleashedSampleCode folder, average-speed-dom.html page.

# LISTING 18.2 HTML Markup for a Calculator Page for Average Speed

Click here to view code image

```
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8" />
<title>Biking Ride Log - Average Speed</title>
</head>
<body>
<div id="header"
style="background-color: lightgray; padding:
20px 20px 20px 20px;">
<a href="Index.html" class="hlink">VS
Unleashed</a>&nbsp; | &nbsp;
<a href="About.html" class="hlink">About</a>
</div>
<div id="content">
<hr />
<hl class='pageTitle'>Calculate Average Speed</hl>
<form action="/" method="post">
<label>Distance:</label>
<input id="distance" type="text" name="distance"
value="" />
<br />
<label>Time (minutes):</label>
<input id="time" type="text" name="time"
value="" />
<br /><br />
<div id="calculation">
<label>Average speed (miles/hour): </label>
<label id="averageSpeed"></label>
</div>
</form>
</div>
<div id="footer">
<hr />
<footer>
<p>&copy; 2015 - VS Unleashed</p>
</footer>
</div>
</body>
</html>
```

Now suppose you want to add client-side code to calculate average speed anytime a user enters a new value into one of the text boxes. You can do so using events. The following walks you through this process: