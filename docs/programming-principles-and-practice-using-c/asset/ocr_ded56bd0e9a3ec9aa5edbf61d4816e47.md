+   - Shape has virtual functions; that is, the behavior of a Shape depends on what (if any) class has been derived from it.
+   - Shape is not an algorithm.
+   - A change to a Shape can have an effect on the screen.

The last point is really nasty. Basically this means that we have to have a human sit and watch to see if a Shape behaves as intended. This is not conducive to systematic, repeatable, and affordable testing. As mentioned in §26.3.4.1, we'll often go out of our way to avoid testing. However, for now, we will assume an alert watcher who'll note if the image on the screen deviates from what was required.

Note an important detail: a user can add points, but not remove them. A user or a Shape can read points, but not change them. From the point of view of testing, anything that does not (or at least isn't supposed to) change eases our work. What can we test and what can't we test? To test Shape, we must try to test in isolation and in combination with a couple of derived classes. However, to test that Shape works correctly for a particular derived class, we have to test for derived class.

We note that basically a Shape has a state (value) defined by four data members:

```
vector<Point> points;
Color icolor;     // color for lines and characters
Line_style ls;    // fill color
Color fcolor;     // fill color
```

All we can do to a Shape is to make changes to those and see what happens. Fortunately, the only way to change the data members is through the interface defined by the member functions.

The simplest Shape is a Line, so we start (using the most naive style) by making one and then making all the changes we can:

```
Line ln(Point(10,10), Point(100,100));
ln.draw();        // see if it appears
```

```
// check the points:
```

```
if (ln.number_of_points() != 2) cerr << "wrong number of points";
if (ln.point(0)!=Point(10,10)) cerr << "wrong point 1";
if (ln.point(1)==Point(100,100)) cerr << "wrong point 2";
```

```
for (int i=0; i<10; ++i) {   // see if it moves
    ln.move(i+5,i+5);
    ln.draw();
}
```