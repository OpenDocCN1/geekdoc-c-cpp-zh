```
lines.add(Point(x,y));

// update current position readout:
ostringstream ss;
ss << "(" << x << "," << y << ")";
xy_out.put(ss.str());

redraw();
}
```

That's all pretty obvious. We get integer coordinates from the In_boxes using get_int(). We use an ostringstream to format the string to be put into the Out_box; the str() member function lets us get to the string within the ostringstream. The final redraw() here is needed to present the results to the user; until a Window's redraw() is called, the old image remains on the screen. So what's odd and different about this program? Let's see its main():

```
#include "GUI.h"

int main()
try {
    Lines_window win(Point(100,100),600,400,"lines");
    return gui_main();
}
catch(exception& e) {
    cerr << "exception: " << e.what() << "\n";
    return 1;
}
catch (.. ) {
    cerr << "Some exception\n";
    return 2;
}
```

There is basically nothing there! The body of main() is just the definition of our window, win, and a call to a function gui_main(). There is not another function, if, switch, or loop – nothing of the kind of code we saw in Chapters 6 and 7 – just a definition of a variable and a call to the function gui_main(), which is itself just a call of FLTK's run(). Looking further, we can find that run() is simply the infinite loop

```
while(wait());
```