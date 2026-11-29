![](bbox=[0.126, 0.078, 0.842, 0.146])

Figure 2-10: Generating an error on purpose

By displaying this message, Unity is telling us that it does not recognize the variable localVariable in the context where it is being used. This is because it was declared locally in the Start method and then used outside this method. So if you see similar messages as you code your game, always check the scope of your variable. This should save you some headaches. :-)

+   Switch back to your code editor and comment or delete the line we just created in the Update method.

```
//print("local variable " + localVariable);
```

In C# you can comment a line of code by adding // to the start of the line. This means that the code will be part of the script, but it will not be executed.

# CREATING A SIMPLE COUNTER

Let's create a simple counter to practice declaring and assigning values to variables. This timer will just count from 0 onwards and use a variable for which the value will be increased overtime (i.e., every frame).

+   Switch back to Unity by pressing ALT + Tab (or CMD + Tab for Mac users).

As you will have to switch from Unity to Mono Develop (or another code editor) a couple of times during development, you can use this shortcut to do so, and it will save you a good bit of time. Imagine saving three seconds 300 times a day! So by pressing ALT + Tab (or APPLE + Tab on a Mac computer) you can switch back to the previous window (or the application that you were using). By keeping ALT pressed and then successively pressing the tab key several times, you can see and select the applications that are currently running on your computer.

+   Add the following line at the top of our class (i.e., MyFirstScript) to declare our counter (just after the declaration for myName).

```
private int counter;
```

+   Then, initialize the variable counter to zero by adding the following code within the Start method.