To test this script and see just how random those numbers are, combine the complete script with an HTML document and `<script>` tags. Listing 8.7 shows the complete random number testing script.

# LISTING 8.7 A Script to Test JavaScript's Random Number Function

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>Math Example</title>
</head>
<body>
<h1>Math Example</h1>
<p>How random are JavaScript's random numbers?<br>
Let's generate 5000 of them and find out.</p>
<script type="text/javascript">
var total = 0;
for (i=0; i<=5000; i++) {
var num = Math.random();
total += num;
if (i % 1000 == 0) {
document.write("Generated " + i + " numbers...<br>");
}
}
var average = total / 5000;
average = Math.round(average * 1000) / 1000;
document.write("<p>Average of 5000 numbers is: " + average + "</p>");
</script>
</body>
</html>
```

To test the script, load the HTML document into a browser. After a short delay, you should see a result. If it's close to 0.5, the numbers are reasonably random. My result was 0.501, as shown in Figure 8.5. If you reload the page, you'll likely get different results, but they should all be around 0.5.

# NOTE

The average you've used here is called an *arithmetic mean*. This type of average isn't a perfect way to test randomness. Actually, all it tests is the distribution of the numbers above and below 0.5. For example, if the numbers turned out to be 2,500 0.4s and 2,500 0.6s, the average would be a perfect 0.5—but they wouldn't be very random numbers. (Thankfully, JavaScript's random numbers don't have this problem.)