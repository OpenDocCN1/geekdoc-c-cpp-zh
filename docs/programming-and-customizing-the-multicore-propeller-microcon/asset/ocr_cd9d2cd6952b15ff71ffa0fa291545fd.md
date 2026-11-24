In Stop, we check if a cog was started by us and, if so, we stop it. The if is a decision command. If its condition—Cog in this case—is “true,” it executes the block of code within it: the indented cogstop command. The condition if statements evaluate can range from simple to elaborate expressions, but the result is always the same: it’s either true or false. In this case, our decision is simple; it means: “If the value in the Cog variable is not zero, execute a cogstop statement.” Remember that Cog was set to cognewn() + 1, giving us a value of 0 (if no cog was started) or a value of 1 through 8 if a cog was started.

Our cogstop (Cog ~ 1) command, if executed, stops the cog whose ID is the value Cog - 1, and then post-clears (~) the Cog variable to zero. We clear it so an additional call to Stop does nothing.

**Tips:** You can find out more about the commands `cognew`, `cogstop`, and `if`, and the post-clear operator (`~`) in the Propeller Tool Help or Propeller Manual.

You may have noticed the first comment in Start and Stop begins with two brackets: `{{`. This is not a mistake; it’s yet another type of comment—a document comment. Use it for embedding documentation right inside the object that can be seen using the Propeller Tool’s Documentation view (see Fig. 2-19).

# USING OUR BUILDING BLOCK OBJECT

Now that our Flash object is ready, others can use it by including its name in an OBJ block, like this one:

```
OBJ
  LED : "Flash"  'Include Flash object
```

![](bbox=[0.08, 0.615, 0.725, 0.925])

Select Documentation view to see an object's compiled documentation.

The Start method's doc comments show up here.