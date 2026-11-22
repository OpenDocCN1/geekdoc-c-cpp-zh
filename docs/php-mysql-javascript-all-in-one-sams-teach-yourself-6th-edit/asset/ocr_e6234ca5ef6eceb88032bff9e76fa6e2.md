These declarations add a ridiculous amount of padding and assign a too-large margin to the bottom of all three elements. You must also add `position:relative` to the footer element definitions in the style sheet so that the footer is visible despite this padding.

At this point, the page looks as shown in Figure 3.16—still not what we want, but closer.

![](bbox=[0.1, 0.23, 0.75, 0.6])

**FIGURE 3.16**
Color fields are now visible, despite the amount of content in the columns.

To clip off all that extra color, add the following to the style sheet for the wrapper ID:

```
overflow: hidden;
```

Figure 3.17 shows the final result: a fixed-width/fluid hybrid layout with the necessary column spacing. I also took the liberty of styling the navigational links and adjusting the margin around the welcome message; you can see the complete style sheet in Listing 3.6.