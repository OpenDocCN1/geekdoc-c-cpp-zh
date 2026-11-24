```
Menu disasters(Point(100,100),60,20,Menu::horizontal,"disasters");
load_disaster_menu(disasters);
win.attach(disasters);
// ...
}
```

This will not work. All those buttons are local to the load_disaster_menu function and attaching them to a menu will not change that. An explanation can be found in §18.5.4 (Don’t return a pointer to a local variable), and an illustration of the memory layout for local variables is presented in §8.5.8. The essence of the story is that after load_disaster_menu() is returned, those local objects have been destroyed and the disasters menu refers to nonexistent (destroyed) objects. The result is likely to be surprising and not pretty. The solution is to use unnamed objects created by new instead of named local objects:

```
// helper function for loading buttons into a menu
void load_disaster_menu(Menu& m)
{
    Point orig(0,0);
    m.attach(new Button(orig,0,0,"flood",cb_flood));
    m.attach(new Button(orig,0,0,"fire",cb_fire));
} // ...
```

The correct solution is even simpler than the (all too common) bug.

# Drill

+   1. Make a completely new project with linker settings for FLTK (as described in Appendix D).
+   2. Using the facilities of Graph_lib, type in the line-drawing program from §16.5 and get it to run.
+   3. Modify the program to use a pop-up menu as described in §16.7 and get it to run.
+   4. Modify the program to have a second menu for choosing line styles and get it to run.

# Review

+   1. Why would you want a graphical user interface?
+   2. When would you want a non-graphical user interface?