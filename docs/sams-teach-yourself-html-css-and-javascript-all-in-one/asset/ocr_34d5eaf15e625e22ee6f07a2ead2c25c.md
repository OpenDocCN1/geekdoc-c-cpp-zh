# LISTING 18.2 Continued

```
document.write("Good afternoon.");
} else if (hours >= 17) {
document.write("Good evening.");
} else {
document.write("Good day.");
}
document.write("</p>");
```

To try this example, save this file as timegreet.js, and then load the timegreet.html file into your browser. Figure 18.1 shows the results of this script.

![](bbox=[0.106, 0.365, 0.525, 0.655])

# FIGURE 18.1 The output of the time greeting example.

# Using Multiple Conditions with switch

In the previous example, you used several if statements in a row to test for different conditions. Here is another example of this technique:

```
if (button=="next") {
window.location="next.html";
} else if (button=="previous") {
window.location="prev.html";
} else if (button=="home") {
window.location="home.html";
} else if (button=="back") {
window.location="menu.html";
}
```