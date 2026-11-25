functions needs to read the value of label, and if so, how. For example:

```
struct Circle {
    // ...
    private:
        int r; // radius
};

```

```
Circle c {Point{100,200},50};
c.r = 9; // OK? No, compile-time error: Circle::r is private

```

As you might have noticed in Chapter 11, we decided to prevent direct access to most data members. Not exposing the data directly gives us the opportunity to check against “silly” values, such as a Circle with a negative radius. For simplicity of implementation, we don’t take full advantage of this opportunity to check against errors, so do be careful with your values. The decision not to consistently and completely check reflects a desire to keep the code short for presentation and the knowledge that if a user (you, us) supplies “silly” values, the result is simply a messed-up image on the screen and not corruption of precious data.

We treat the screen (seen as a set of Windows) purely as an output device. We can display new objects and remove old ones, but we never ask “the system” for information that we don’t (or couldn’t) know ourselves from the data structures we have built up representing our images.

# 12.2 Shape

Class Shape represents the general notion of something that can appear in a Window on a screen:

+   - It is the notation that ties our graphical objects to our Window abstraction, which in turn provides the connection to the operating system and the physical screen.
+   - It is the class that deals with color and the style used to draw lines. To do that it holds a Line_style, a Color for lines, and a Color for fill.
+   - It can hold a sequence of Points and has a basic notation of how to draw them.

Experienced designers will recognize that a class doing three things probably has problems with generality. However, here, we need something far simpler than the most general solution.

We'll first present the complete class and then discuss its details:

```
struct Shape { // deals with color and style, and holds sequence of lines
    virtual ~Shape() {} // destructor: see §15.5.2

    Shape(const Shape&) = delete; // prevent copying: see §12.4.1
    Shape& operator=(const Shape&) = delete;

    virtual void move(int dx, int dy); // move the shape +=dx and +=dy

    void set_color(Color col) { lcolor = col; redraw(); } // write
    Color color() const { return lcolor; } // read
}

```