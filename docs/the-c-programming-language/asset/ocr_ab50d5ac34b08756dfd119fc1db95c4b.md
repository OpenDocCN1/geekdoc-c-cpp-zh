```
```cpp
int get_value() override; // Get value from user and deposit it in val
void prompt() override;
};
```
```

The data members of `lval_box` were declared `protected` to allow access from derived classes. Thus, `lval_slider::get_value()` can deposit a value in `lval_box::val`. A `protected` member is accessible from a class's own members and from members of derived classes, but not to general users (see §20.5).

In addition to `lval_slider`, we would define other variants of the `lval_box` concept. These could include `lval_dial`, which lets you select a value by turning a knob; `Flashing_lval_slider`, which flashes when you ask it to `prompt()`; and `Popup_lval_slider`, which responds to `prompt()` by appearing in some prominent place, thus making it hard for the user to ignore.

From where would we get the graphics stuff? Most user-interface systems provide a class defining the basic properties of being an entity on the screen. So, if we use the system from “Big Bucks Inc.,” we would have to make each of our `lval_slider`, `lval_dial`, etc., classes a kind of `BBwidget`. This would most simply be achieved by rewriting our `lval_box` so that it derives from `BBwidget`. In that way, all our classes inherit all the properties of a `BBwidget`. For example, every `lval_box` can be placed on the screen, obey the graphical style rules, be resized, be dragged around, etc., according to the standard set by the `BBwidget` system. Our class hierarchy would look like this:

```
```cpp
class lval_box : public BBwidget { /* ... */ };    // rewritten to use BBwidget
class lval_slider : public lval_box { /* ... */ };
class lval_dial : public lval_box { /* ... */ };
class Flashing_lval_slider : public lval_slider { /* ... */ };
class Popup_lval_slider : public lval_slider { /* ... */ };
```
```

or graphically:

![](bbox=[0.4, 0.65, 0.7, 0.82])

# ### 21.2.1.1 Critique

This design works well in many ways, and for many problems this kind of hierarchy is a good solution. However, there are some awkward details that could lead us to look for alternative designs.

We rethought `BBwidget` as the base of `lval_box`. This is not quite right (even if this style is common in real-world systems). The use of `BBwidget` isn't part of our basic notion of an `lval_box`; it is an implementation detail. Deriving `lval_box` from `BBwidget` elevated an implementation detail to a first-level design decision. That can be right. For example, using the environment defined by “Big Bucks Inc.” may be a key decision based on how our organization conducts its business. However, what if we also wanted to have implementations of our `lval_boxes` for systems from “Imperial