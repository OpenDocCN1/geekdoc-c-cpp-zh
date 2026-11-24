This time, the top message shows [pep8] trailing whitespace on top, and 14; int on the bottom. Again, the bottom part is just informational, telling you that the 14 is stored as an integer. The error is the trailing whitespace. What this means is that, for whatever reason, there happens to be a blank space after the 14 on that line. You can't see it, because it's just a space. But if you click the end of that line and press Backspace until the cursor is right up to the 4 in 14, then you will have eliminated any trailing spaces, and that should clear that error.

Keep in mind that not all red errors are the same and not all green errors are the same. So don't make any assumptions. In general, red errors are likely to prevent the app from running correctly, while green errors are just stylistic errors. But you won't know, specifically, what the error is unless you click the wavy underline and leave the mouse pointer there until you see the message. And the error won't go away until you take whatever action is required to fix that error.

![](bbox=[0.15, 0.34, 0.22, 0.41])

If the Pep 8 errors really drive you nuts when trying to learn, remember you can go into the VS Code Workspace Settings and turn off the Python+ Linting: Pep8Enabled setting so it doesn't check your code so aggressively.

# Putting Code Together

The exercises you've just completed explain how to type, save, run, change, and save again, run an app again after making your changes. All those different things define what you'll be doing with any kind of software development in any language. So you want to practice them often until they become second nature to you. But don't worry, that doesn't mean you have to do this one chapter over and over again to get the hang of it. You'll be using all these same skills throughout this book as you work your way from absolute beginner to hot-shot twenty-first century Python developer.