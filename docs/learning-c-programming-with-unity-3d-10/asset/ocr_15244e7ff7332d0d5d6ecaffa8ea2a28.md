![](bbox=[0.306, 0.088, 0.696, 0.368])

Adding regions to your code can help collapse sections of code. Adding too many different #ifdef and #region tags might work against you. Having more hash tags in your code than actual functions defeats the purpose of why these are used to begin with.

![](bbox=[0.306, 0.45, 0.696, 0.5])

Though used wisely in a long class, a few regions can help. A #region can be nested inside of another region. Once inside of a region you're able to collapse sections of a long function to help you observe relations between variables that might be far apart.

![](bbox=[0.306, 0.58, 0.696, 0.77])

In the above code, the #region SPECIFICPART could be quite long. MonoDevelop is also aware of your regions. Notice the small pop-up on the top right of the IDE.

![](bbox=[0.4, 0.83, 0.6, 0.93])