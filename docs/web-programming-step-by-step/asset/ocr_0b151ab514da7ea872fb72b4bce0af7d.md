# 8.3.5 While Loops

A while loop is another statement like the for loop that is used to achieve repetition. Unlike for loops, while loops are most often used for what is called indefinite repetition, where the number of repetitions is not known in advance. The syntax and behavior of the while loop in JavaScript is the same as what you would expect from Java, C, or C++, and is shown in Example 8.40.

```
while (test) {
 statements;
 }
```

# Example 8.40 Syntax template for while loop

For example, Example 8.41 uses a while loop to find the next 10 leap years after a given year typed by the user. Recall that a leap year is one that is divisible by 4, except for multiples of 100 that are not divisible by 400 (such as 1900 and 2100). A while loop is appropriate to solve this problem because we must check each year after the one typed by the user, and we don't know exactly how many years we'll need to test before we'll find the 10th leap year.

```
<h1>Leap Years</h1>
<p>Type a year:</p>
<div>
<input id="year" type="text" size="24" />
<button onclick="leapYears();">Compute Leap Years</button> <br />
<span id="output"></span>
</div>
```

```
// Displays the next 10 leap years after a given year.
function leapYears() {
 var input = document.getElementById("year");
 var year = parseInt(input.value);
 var output = document.getElementById("output");
 output.innerHTML = "Next 10 leap years after " + year + ": ";
 var count = 0;
 while (count < 10) {
 if (year % 400 == 0 || (year % 100 != 0 && year % 4 == 0)) {
 count++;
 output.innerHTML += " " + year;
 }
 year++;
 }
}
```

# Leap Years

Type a year.

![](bbox=[0.046, 0.855, 0.65, 0.905])

# Example 8.41 while loop