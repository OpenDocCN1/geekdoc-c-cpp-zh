
int get_value() override; // If get value from user and deposit it in val
void prompt() override;
};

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

![](img/998771956065977f4779cce408a47b13_630_0.png)

## 21.2.1.1 Critique

This design works well in many ways, and for many problems this kind of hierarchy is a good solution. However, there are some awkward details that could lead us to look for alternative designs.

We refitted BBwidget as the base of ival_box. This is not quite right (even if this style is common in real-world systems). The use of BBwidget isn't part of our basic notion of an ival_box; it is an implementation detail. Deriving ival_box from BBwidget elevated an implementation detail to a first-level design decision. That can be right. For example, using the environment defined by "Big Bucks Inc." may be a key decision based on how our organization conducts its business. However, what if we also wanted to have implementations of our ival_boxes for systems from "Imperial Bananas," "Liberated Software," and "Compiler Whizzes?" We would have to maintain four distinct versions of our program:

```
class ival_box : public BBwidget { /* ... */ }; // BB version
class ival_box : public CWwidget { /* ... */ }; // CW version
class ival_box : public IBwidget { /* ... */ }; // IB version
class ival_box : public LSwindow { /* ... */ }; // LS version
```

Having many versions could result in a version control nightmare.

In reality, we are unlikely to find a simple, coherent, two-letter prefix scheme. More likely, the libraries from different purveyors would be in different namespaces and use different terminologies for similar concepts, such as BigWidgets::Widget, Wizzies::control, and LS::window. But that does not affect our class hierarchy design, so to simplify I ignore naming and namespace issues.

Another problem is that every derived class shares the basic data declared in ival_box. That data is, of course, an implementation detail that also crept into our ival_box interface. From a practical point of view, it is also the wrong data in many cases. For example, an ival_slider doesn’t need the value stored specifically. It can easily be calculated from the position of the slider when someone executes get_value(). In general, keeping two related, but different, sets of data is asking for trouble. Sooner or later someone will get them out of sync. Also, experience shows that novice programmers tend to mess with protected data in ways that are unnecessary and that cause maintenance problems. Data members are better kept private so that writers of derived classes cannot mess with them. Better still, data should be in the derived classes, where it can be defined to match requirements exactly and cannot complicate the life of unrelated derived classes. In almost all cases, a protected interface should contain only functions, types, and constants.

Deriving from BBwidget gives the benefit of making the facilities provided by BBwidget available to users of ival_box. Unfortunately, it also means that changes to class BBwidget may force users to recompile or even rewrite their code to recover from such changes. In particular, the way most C++ implementations work implies that a change in the size of a base class requires a recompilation of all derived classes.

Finally, our program may have to run in a mixed environment in which windows of different user-interface systems coexist. This could happen either because two systems somehow share a screen or because our program needs to communicate with users on different systems. Having our user-interface systems “wired in” as the one and only base of our one and only ival_box interface just isn’t flexible enough to handle those situations.

## 21.2.2 Interface Inheritance

So, let’s start again and build a new class hierarchy that solves the problems presented in the critique of the traditional hierarchy:

- [1] The user-interface system should be an implementation detail that is hidden from users who don’t want to know about it.
- [2] The ival_box class should contain no data.
- [3] No recompilation of code using the ival_box family of classes should be required after a change of the user-interface system.
- [4] ival_boxes for different interface systems should be able to coexist in our program.

Several alternative approaches can be taken to achieve this. Here, I present one that maps cleanly into the C++ language.

First, I specify class `ival_box` as a pure interface:

```
class ival_box {
public:
    virtual int get_value() = 0;
    virtual void set_value(int) = 0;
    virtual void reset_value(int) = 0;
    virtual void prompt() = 0;
    virtual bool was_changed() const = 0;
    virtual ~ival_box() { }
};
```

This is much cleaner than the original declaration of `ival_box`. The data is gone and so are the simplistic implementations of the member functions. Gone, too, is the constructor, since there is no data for it to initialize. Instead, I added a virtual destructor to ensure proper cleanup of the data that will be defined in the derived classes.

The definition of `ival_slider` might look like this:

```
class ival_slider : public ival_box, protected BBwidget {
public:
    ival_slider(int,int);
    ~ival_slider() override;
    int get_value() override;
    void set_value(int) override;
    // ...
protected:
    // ... functions overriding BBwidget virtual functions
    // e.g., BBwidget::draw(), BBwidget::mousehit() ...
private:
    // ... data needed for slider ...
};
```

The derived class `ival_slider` inherits from an abstract class (`ival_box`) that requires it to implement the base class's pure virtual functions. It also inherits from `BBwidget` which provides it with the means of doing so. Since `ival_box` provides the interface for the derived class, it is derived using `public`. Since `BBwidget` is only an implementation aid, it is derived using `protected` (§20.5.2). This implies that a programmer using `ival_slider` cannot directly use facilities defined by `BBwidget`. The interface provided by `ival_slider` is the one inherited from `ival_box` plus what `ival_slider` explicitly declares. I used `protected` derivation instead of the more restrictive (and usually safer) `private` derivation to make `BBwidget` available to classes derived from `ival_slider`. I used explicit `override` because this "widget hierarchy" is exactly the kind of large, complicated hierarchy where being explicit can help minimize confusion.

Deriving directly from more than one class is usually called *multiple inheritance* (§21.3). Note that `ival_slider` must override functions from both `ival_box` and `BBwidget`. Therefore, it must be derived directly or indirectly from both. As shown in §21.2.1.1, deriving `ival_slider` indirectly from `BBwidget` by making `BBwidget` a base of `ival_box` is possible, but doing so has undesirable side
