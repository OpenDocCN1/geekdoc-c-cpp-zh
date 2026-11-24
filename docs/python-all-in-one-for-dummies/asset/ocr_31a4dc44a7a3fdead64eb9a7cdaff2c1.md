Indentation means a lot in Python, as you’ll see shortly. But first, consider a few simple examples with this simple syntax. You can try it for yourself in a Jupyter notebook or .py file.

Figure 2–1 shows a simple example in which the sun variable receives the down string. Then an if statement checks to see whether the sun variable equals the word down and, if it does, prints a Good night! message. Then it just continues on normally to print an I am here message.

![](bbox=[0.14, 0.26, 0.58, 0.36])

> Make sure you always use two equal signs with no space between (==) to test equality. This rule is easy to forget. If you type it incorrectly, the code won’t work as expected.

If you use and activate GitHub Copilot in VS Code (see Book 1, Chapter 1 for more on GitHub Copilot), it will try to anticipate your “if” statement, and perhaps type a suggestion in grayed-out text. You can accept the suggested code just by pressing Tab. You can also modify the suggested code after you’ve accepted it.

If you run the same code with some word other than down in the sun variable, the first print is ignored. But the next line is executed normally because it’s not dependent on the condition being true, as shown in Figure 2–2.

![](bbox=[0.14, 0.63, 0.58, 0.72])

In the second example, it isn’t true that the sun variable equals down; therefore the rest of that line is ignored and only the next line is executed.

In these two examples, the code to be executed when the condition proves true is on the same line as the if. However, often you want to do more than one thing when the condition proves true. For that, you’ll need to indent each line to be executed only if the condition proves true. And code that isn’t indented below the if is executed whether the condition proves true or not. The recommendation