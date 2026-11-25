```
```cpp
void Lines_window::next()    // The action performed by next_xy when woken up
{
    if (next_xy_last_result()== In_box::accepted) {    // check if the value has changed
        string s = next_xy_last_string_value();    // read coordinate pair
        istringstream iss { s };
        int x = 0;
        char ch = 0;
        int y = 0;
        iss >> x >> ch >> y;
        Lines.add(Point{x, y});
    }
    ostringstream oss;    // update current position readout
    oss << "(" << x << ",< " << y << ">";
    xy_out.put(oss.str());
}
next_xy.clear_last_result();    // clear the box
}
```
```

We use an istringstream (§9.11) to read the integer coordinates from input and an ostringstream (§9.11) to format the string to be put into the Out_box. If a user enters something that isn't an integer coordinate value, we just default to zero. The test is there to handle the case where a user hits ESC rather than enter/return.

So what's odd and different about this program? Let's see its main():

```
```cpp
#include "GUI.h"

int main()
try {
    Application app;    // create a GUI application
    Lines_window win (app.Point(100,100),600,400,"lines");    // our window
    return app.gui_main();    // start the GUI application
}
catch(exception& e) {
    cerr << "exception: " << e.what() << '\n';
}
catch (...) {
    cerr << "Some exception\n";
    return 2;
}
```
```

There is basically nothing here! The body of main() is just the definition of our window, win, preceded with the request to create a Qt GUI application and succeeded by a call to give control to the GUI system. There is nothing another function, if, switch, or loop – nothing of the kind of code we saw in Chapter 5 and Chapter 6 – just a definition of a variable and a call to the GUI system's main loop, gui_main(), which is simply the infinite loop.

Except for a few implementation details we have seen all of the code that makes our “lines” program run. We have seen all of the fundamental logic. So what happens?