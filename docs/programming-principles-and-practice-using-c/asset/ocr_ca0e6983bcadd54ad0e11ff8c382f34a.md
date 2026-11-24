```
win.attach(c);
win.attach(m);
win.attach(e);

win.attach(sizes);
win.attach(cali);
win.set_label("Canvas #12");
win.wait_for_button();
```

Can you guess what this code does? Is it obvious?

![](bbox=[0.2, 0.31, 0.77, 0.61])

The connection between the code and what appears on the screen is direct. If you don't yet see how code caused that output, it soon will become clear. Note the way we used a stringstream (§11.4) to format the text object displaying sizes.

# 12.8 Getting this to run

We have seen how to make a window and how to draw various shapes in it. In the following chapters, we'll see how those Shape classes are defined and show more ways of using them.

Getting this program to run requires more than the programs we have presented so far. In addition to our code in main(), we need to get the interface library code compiled and linked to our code, and finally, nothing will run unless the FLTK library (or whatever GUI system we use) is installed and correctly linked to ours.