Color defines the notion of a color and gives symbolic names to a few of the more common colors:

```
struct Color {
    enum Color_type {
        red, blue, green,
        yellow, white, black,
        magenta, cyan, dark_red,
        dark_green, dark_yellow, dark_blue,
        dark_magenta, dark_cyan,
        palette_index,
        rgb
    };
    enum Transparency { invisible = 0, visible=255 };

    Color(Color_type c) :ct(c), ct(ct), v{visible} { } // named colors
    Color(Color_type cc, Transparency vv) :ct{cc}, v{vv} { }
    Color(int cc) // choose from palette of 256 popular colors
        :ct{cc}, ct(Color_type::palette_index), v{visible} { }
    Color(Transparency vv) :ct{}, ct(Color_type::black), v{vv} { }
    Color(int r, int g, int b, ct{ct}, ct(Color_type::rgb), rgb_color{r,g,b}, v{visible} { } // RGB

    int as_int() const { return c; }
    int red_component() const { return rgb_color.r; }
    int green_component() const { return rgb_color.g; }
    int blue_component() const { return rgb_color.b; }
    Color_type type() const { return ct; }

    char visibility() const { return v; }
    void set_visibility(Transparency vv) { v=vv; }

    private:
        int c = 0;
        Color_type ct = black;
        struct Rgb { int r; int g; int b; };
        Rgb rgb_color = {0,0,0};
        Transparency v;
};
```

The purpose of Color is

+   - To hide the implementation's notion of color
+   - To map between integer encodings of colors and the implementation's notion of color
+   - To give the color constants a scope
+   - To provide a simple version of transparency (visible and invisible)

As ever, when a class represents something in the real world that people can see and care about, complexity and alternatives creep in.

You can pick colors

+   - From the list of named colors, for example, Color::dark_blue.
+   - By picking from a small "palette" of colors that most screens display well by specifying a value in the range 0–255; for example, Color(99) is a dark green (§11.7.3).