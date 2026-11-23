of these entries end in a capital letter: mouseX and mouseY). These are two “variables” that are built into Processing and continuously keep track of the current pixel location of the mouse pointer when it is over the canvas. (We’ll learn much more about variables in the chapters that follow).

Now, press the Run button. If you move your mouse pointer over the canvas, you should see something like the following appear:

![](bbox=[0.405, 0.212, 0.595, 0.342])

We see this result because, over and over again, Processing draws a 20-pixel by 10-pixel ellipse at the current location of the mouse pointer. You now have an interactive Processing sketch.

Hopefully, this brief tour gives you a taste of the nature of Processing. Again, this last animated and interactive sketch makes use of some advanced features that won’t be covered until Chapter 7, so do not worry about not understanding all the details in this example. Rest assured, the features of Processing will be introduced to you thoroughly and gradually over the course of this book.

# Exercises

+   1) Modify the “Hello, World!” example from this chapter so that when you run the program, your first name is displayed in the greeting instead.

Example: Hello, Rebecca!

+   2) Modify the code from the “Hello, World!” example in this chapter to the following:

```
println("Hello, World");
println("Welcome to Processing!");
```

Run the modified program to see what output is produced.

+   3) Modify the previous example so that it produces the following output:

```
Hello, World!
Welcome to Processing!
Let's get started.
```