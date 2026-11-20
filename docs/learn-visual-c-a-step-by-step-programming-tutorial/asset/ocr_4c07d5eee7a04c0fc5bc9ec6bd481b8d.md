```
{
    this.WidgetArms = 4;
}
```

This constructor will first invoke the Widget constructor, then add the new property value.

Now, return to the **WidgetExample.cs** code and delete the three lines defining properties for the ArmedWidget and the line printing out the number of arms (since that information is now in the **Describe Widget** method). Run the modified application and note in the output window:

![](bbox=[0.01, 0.22, 0.49, 0.46])

As expected, the new default armed widget is red, size 12, and has 4 arms.

We're done playing with our widget example. The information you've learned should help when you want to implement custom objects in your applications. The final version of our Widget Class example is saved in the **Widget Class** folder in the **LearnVCS/VCS Code\\Class 3** folder.

Let's leave our ‘make-believe’ widget world and do a real-world OOP example. We'll modify the savings account example we did in Class 2 using a **Savings** object.