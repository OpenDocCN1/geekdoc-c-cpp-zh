A driver of an electric car doesn't have to learn how controls even though the car's engine is very different. Neither does the programmer who uses an object with an improved implementation—as long as the same methods are provided.

![](bbox=[0.51, 0.085, 0.89, 0.315])

![](bbox=[0.07, 0.35, 0.22, 0.45])

+   1. Is the method call "Hello, World".print() legal? Why or why not?
+   2. When using a str object, you do not know how it stores its characters. How can you access them?
+   3. Describe a way in which a str object might store its characters.
+   4. Suppose the providers of your Python interpreter decide to change the way that a str object stores its characters, and they update the str method implementations accordingly. Which parts of your code do you need to change when you get the new interpreter?

Practice It Now you can try these exercises at the end of the chapter: R9.1, R9.4.

# 9.2 Implementing a Simple Class

In this section, we look at the implementation of a very simple class. You will see how objects store their data, and how methods access the data of an object. Knowing how a very simple class operates will help you design and implement more complex classes later in this chapter.

Our first example is a class that models a tally counter, a mechanical device that is used to count people—for example, to find out how many people attend a concert or board a bus (see Figure 1).

Whenever the operator pushes a button, the counter value advances by one. We model this operation with a click method. A physical counter has a display to show the current value. In our simulation, we use a getValue method instead.

Here is an example of using the counter class. First, we construct an object of the class:

```
tally = Counter()
```

![](bbox=[0.65, 0.63, 0.89, 0.79])

Figure 1 A Tally Counter