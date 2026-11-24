Figure 6-4 shows the code and the result of running it in a Jupyter cell.

![](bbox=[0.252, 0.142, 0.765, 0.452])

FIGURE 6-4: Creating a member from the Member class in a Jupyter cell.

In the figure, you can see that the first line of output is

```
<__main__.Member object at 0x0000022175AE2160>
```

This output tells you that new_guy is an object created from the Member class. The number at the end is its location in memory. Don't worry about that; you won't need to know about memory locations right now.

The next three lines of output are

```
Rambo
Rocco Moe
class '__main__.Member'
```

The first line is the user name of new_guy (new_guy.user_name), and the second line is the full name of new_guy (new_guy.full_name). The last line is the type and tells you that new_guy is an instance of the Member class.

> Much as we hate to put any more burden on your brain cells right now, the words object and property are synonymous with instance and attribute. The new_guy instance of the Member class can also be called an object, and the full_name and user_name attributes of new_guy can also be called properties of that object.