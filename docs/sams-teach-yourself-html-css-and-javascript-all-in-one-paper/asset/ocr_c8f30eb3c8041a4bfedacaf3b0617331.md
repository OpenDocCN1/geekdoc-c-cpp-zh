# NOTE

The % symbol in the previous code is the modulo operator, which gives you the remainder after dividing one number by another. Here it is used to find even multiples of 1,000.

```
```
num = Math.random();
total += num;
}
```
```

Depending on the speed of your computer, it might take a few seconds to generate those 5,000 random numbers. Just to be sure something is happening, the script will display a status message after each 1,000 numbers:

```
```
if (i % 1000 == 0) {
document.write("Generated " + i + " numbers...<br/>");
```
```

The final part of your script will calculate the average by dividing totala by 5,000. Your script can also round the average to three decimal places:

```
```
average = total / 5000;
average = Math.round(average * 1000) / 1000;
document.write("<h2>Average of 5000 numbers: " + average + "</h2>");
```
```

To test this script and see just how random those numbers are, combine the complete script with an HTML document and <script> tags. Listing 17.7 shows the complete random number testing script.

# LISTING 17.7 A Script to Test JavaScript's Random Number Function

```
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Math Example</title>
</head>
<body>
<h1>Math Example</h1>
<p>How random are JavaScript's random numbers?
Let's generate 5000 of them and find out.</p>
<script type="text/javascript">
total = 0;
for (i=1; i<=5000; i++) {
    num = Math.random();
    total += num;
    if (i % 1000 == 0) {
    document.write("Generated " + i + " numbers...<br/>");
    }
}
average = total / 5000;
average = Math.round(average * 1000) / 1000;
document.write("<h2>Average of 5000 numbers: " + average + "</h2>");
</script>
</body>
</html>
```
```