```
void set_label(const string& s) { lab = s; }
string label() const { return lab; }

void set_font(Font f) { fnt = f; }
Font font() const { return fnt; }

void set_font_size(int s) { fnt_sz = s; }
int font_size() const { return fnt_sz; }

private:
    string lab;    // label
    Font fnt;
    int fnt_sz;
};
```

Text has its own draw_lines() because only the Text class knows how its string is stored:

```
void Text::draw_lines() const
{
    fl_draw(lab.c_str(),point(0).x,point(0).y);
}
```

The color of the characters is determined exactly like the lines in shapes composed of lines (such as Open_polyline and Circle), so you can choose a color using set_color() and see what color is currently used by color(). The character size and font are handled analogously. There is a small number of predefined fonts:

```
class Font { // character font
public:
enum Font_type {
    helvetica=FL_HELVETICA,
    helvetica_bold=FL_HELVETICA_BOLD,
    helvetica_italic=FL_HELVETICA_ITALIC,
    helvetica_bold_italic=FL_HELVETICA_BOLD_ITALIC,
    courier=FL_COURIER,
    courier_bold=FL_COURIER_BOLD,
    courier_italic=FL_COURIER_ITALIC,
    courier_bold_italic=FL_COURIER_BOLD_ITALIC,
    times_FL_TIMES,
    times_bold=FL_TIMES_BOLD,
    times_italic=FL_TIMES_ITALIC,
```