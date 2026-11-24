If there is a people.csv file but it’s empty or contains only column headings, this is all the program shows:

```
Your people.csv file doesn’t have enough stuff.
```

Assuming neither error happened, then the code under the else: runs and shows whatever is in the file on the screen.

So as you can see, exception handling lets you plan ahead for errors caused by vulnerabilities in your code. We’re not taking about bugs in your code or coding errors here. We’re generally talking about outside resources that the program needs to run correctly.

When those outside resources are missing or insufficient, you don’t have to let the program just “crash” and display any nerd-o-rama error message on the screen to baffle your users. Instead, you can catch the exception and show them some text that tells them exactly what’s wrong, which will, in, turn, help them fix that problem and run the program again, successfully this time. That’s what exception handling is all about.