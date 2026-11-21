Objects include **graphics primitives** such as lines and text, as well as the axes used to orient the objects. The objects are organized hierarchically, and there are properties associated with each object. This is the basis of **object-oriented programming**: objects are organized hierarchically (e.g., a **parent** comes before its **children** in the hierarchy) and this hierarchy has ramifications in terms of the properties, generally children inherit properties from the parents.

![](bbox=[0.56, 0.1, 0.92, 0.46])

The hierarchy in MATLAB, as seen in the Help, “Organization of Graphics Objects,” can be summarized as follows:

| Figure | Parent |
| :--- | :--- |
| Axes | | 
| Core Objects | Plot Objects | Children |

In other words, the Figure Window includes Axes, which are used to orient **Core objects** (primitives such as line, rectangle, text, and patch) and Plot Objects (which are used to produce the different plot types such as bar charts and area plots).

# ## 11.5.1 Plot Objects and Properties

The various plot functions return a handle for the plot object, which can then be stored in a variable. In the following, the plot function plots a sin function in a Figure Window (as shown in Figure 11.17) and returns a real number, which is the object handle. (Don’t try to make sense of the actual number used for the handle!) This handle will remain valid as long as the object exists.

```
>> x = -2*pi: 1/5 : 2*pi;
>> y = sin(x);
>> p1 = plot(x,y)
h1 =
   159.0142
>> xlabel('x*')
>> ylabel('sin(x*)')
```

> **Note**
> The Figure Window should not be closed, as that would make the object handle invalid as the object wouldn't exist anymore!