Next time you run the app, it will run and you won't get a syntax error for that line.

If you have linting and PEP 8 enabled in your Workspace settings, as described in Chapter 3, then you may see red wavy underlines or green wavy underlines on code that appears to be perfectly okay. Touching the mouse pointer to such an underline will usually show a message at the mouse pointer indicating what the problem is, as in Figure 4-7.

![](bbox=[0.1, 0.25, 0.65, 0.36])

The first part of the message reads:

```
[pep8] missing whitespace around operator
```

That's telling you that this particular error is related to Pep 8 syntax, which says you should put whitespace around operators.

The second part just tells you that the variable named quantity contains an integer (int), a whole number. That's not an error, just information.

To fix the error, put whitespace around the = sign. In other words, us the spacebar on your keyboard to put a space before the = sign, and then another space after the = sign.

Now let's suppose you fix that spacing issue but still see a green wavy underline under the 14. What's up with that? Well, to find out, simply click the green wavy underline and leave the mouse pointer sitting right there until you see an explanation, as in Figure 4-8.

![](bbox=[0.1, 0.75, 0.55, 0.9])