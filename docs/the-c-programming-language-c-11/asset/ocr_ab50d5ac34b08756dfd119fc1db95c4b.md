```
int get_value() override; // If get value from user and deposit it in val
void prompt() override;
};
```

The data members of ival_box were declared protected to allow access from derived classes. Thus, ival_slider::get_value() can deposit a value in ival_box::val. A protected member is accessible from a class's own members and from members of derived classes, but not to general users (see §20.5).

In addition to ival_slider, we would define other variants of the ival_box concept. These could include ival_dial, which lets you select a value by turning a knob; Flashing_ival_slider, which flashes when you ask it to prompt(); and Popup_ival_slider, which responds to prompt() by appearing in some prominent place, thus making it hard for the user to ignore.

From where would we get the graphics stuff? Most user-interface systems provide a class defining the basic properties of being an entity on the screen. So, if we use the system from "Big Bucks Inc.", we would have to make each of our ival_slider, ival_dial, etc., classes a kind of BBwidget. This would most simply be achieved by rewriting our ival_box so that it derives from BBwidget. In that way, all our classes inherit all the properties of a BBwidget. For example, every ival_box can be placed on the screen, obey the graphical style rules, be resized, be dragged around, etc., according to the standard set by the BBwidget system. Our class hierarchy would look like this:

```
class ival_box : public BBwidget { /* ... */ }; // It rewritten to use BBwidget
class ival_slider : public ival_box { /* ... */ };
class ival_dial : public ival_box { /* ... */ };
class Flashing_ival_slider : public ival_slider { /* ... */ };
class Popup_ival_slider : public ival_slider { /* ... */ };
```

or graphically:

![](bbox=[0.25, 0.56, 0.7, 0.72])

# 21.2.1.1 Critique

This design works well in many ways, and for many problems this kind of hierarchy is a good solution. However, there are some awkward details that could lead us to look for alternative designs.

We refit(ed BBwidget as the base of ival_box. This is not quite right (even if this style is common in real-world systems). The use of BBwidget isn't part of our basic notion of an ival_box; it is an implementation detail. Deriving Ival_box from BBwidget elevated an implementation detail to a first-level design decision. That can be right. For example, using the environment defined by "Big Bucks Inc." may be a key decision based on how our organization conducts its business. However, what if we also wanted to have implementations of our ival_boxes for systems from "Imperial