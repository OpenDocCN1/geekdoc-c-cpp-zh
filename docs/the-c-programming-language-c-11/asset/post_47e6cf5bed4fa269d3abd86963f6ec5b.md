
or graphically:

![](img/998771956065977f4779cce408a47b13_652_0.png)

Surprisingly, there are no fundamental run-time or space advantages to one design over the other. There are logical differences, though. In the replicated `Ival_slider` design, a `BB_popup_ival_slider` can't be implicitly converted to an `Ival_slider` (because that would be ambiguous):

```
void f(Ival_slider* p);
void g(BB_popup_ival_slider* p)
{
    f(p); // error: Popup_ival_slider::Ival_slider or BB_ival_slider::Ival_slider?
}
```

On the other hand, it is possible to construct plausible scenarios where the sharing implied in the virtual base design causes ambiguities for casts from the base class (§22.2). However, such ambiguities are easily dealt with.

How do we choose between virtual base classes and replicated base classes for our interfaces? Most often, of course, we don't get a choice because we have to conform to an existing design. When we do have a choice, we can take into account that (surprisingly) the replicated base solution tends to lead to slightly smaller objects (because there is no need for data structures supporting sharing) and that we often get our interface objects from “virtual constructors” or “factory functions” (§21.2.4). For example:

```
Popup_ival_slider* popup_slider_factory(args)
{
    // ...
    return new BB_popup_ival_slider(args);
    // ...
}
```

No explicit conversion is needed to get from an implementation (here, `BB_popup_ival_slider`) to its direct interfaces (here, `Popup_ival_slider`).

### 21.3.6.1 Overriding Virtual Base Functions

A derived class can override a virtual function of its direct or indirect virtual base class. In particular, two different classes might override different virtual functions from the virtual base. In that way, several derived classes can contribute implementations to the interface presented by a virtual base class. For example, the `Window` class might have functions `set_color()` and `prompt()`. In that case, `Window_with_border` might override `set_color()` as part of controlling the color scheme, and `Window_with_menu` might override `prompt()` as part of its control of user interactions:

```
class Window {
// ...
virtual void set_color(Color = 0); // set background color
virtual void prompt() = 0;
};

class Window_with_border : public virtual Window {
// ...
void set_color(Color) override; // control background color
};

class Window_with_menu : public virtual Window {
// ...
void prompt() override; // control user interactions
};

class My_window : public Window_with_menu, public Window_with_border {
// ...
};
```

What if different derived classes override the same function? This is allowed if and only if some overriding class is derived from every other class that overrides the function. That is, one function must override all others. For example, My_window could override prompt() to improve on what Window_with_menu provides:

```
class My_window : public Window_with_menu, public Window_with_border {
// ...
void prompt() override; // don't leave user interactions to base
};
```

or graphically:

![](img/998771956065977f4779cce408a47b13_653_0.png)

If two classes override a base class function, but neither overrides the other, the class hierarchy is an error. The reason is that no single function can be used to give a consistent meaning for all calls independently of which class they use as an interface. Or, using implementation terminology, no virtual function table can be constructed because a call to that function on the complete object would be ambiguous. For example, had Radio in §21.3.5 not declared write(), the declarations of write() in Receiver and Transmitter would have caused an error when defining Radio. As with Radio, such a conflict is resolved by adding an overriding function to the most derived class.

A class that provides some – but not all – of the implementation for a virtual base class is often called a mixin.

## 21.4 Advice

- [1] Use `unique_ptr` or `shared_ptr` to avoid forgetting to `delete` objects created using `new`; §21.2.1.
- [2] Avoid data members in base classes intended as interfaces; §21.2.1.1.
- [3] Use abstract classes to express interfaces; §21.2.2.
- [4] Give an abstract class a virtual destructor to ensure proper cleanup; §21.2.2.
- [5] Use `override` to make overriding explicit in large class hierarchies; §21.2.2.
- [6] Use abstract classes to support interface inheritance; §21.2.2.
- [7] Use base classes with data members to support implementation inheritance; §21.2.2.
- [8] Use ordinary multiple inheritance to express a union of features; §21.3.
- [9] Use multiple inheritance to separate implementation from interface; §21.3.
- [10] Use a virtual base to represent something common to some, but not all, classes in a hierarchy; §21.3.5.

## Run-Time Type Information

> Premature optimization is the root of all evil.
> – Donald Knuth.

> On the other hand,
> we cannot ignore efficiency.
> – Jon Bentley

- Introduction
- Class Hierarchy Navigation dynamic cast; Multiple Inheritance; static_cast and dynamic_cast; Recovering an Interface
- Double Dispatch and Visitors Double Dispatch; Visitors
- Construction and Destruction
- Type Identification
- Extended Type Information
- Uses and Misuses of RTTI
- Advice

### 22.1 Introduction

In general, a class is constructed from a lattice of base classes. Such a class lattice is often called a class hierarchy. We try to design classes so that users need not be unduly concerned about the way a class is composed out of other classes. In particular, the virtual call mechanism ensures that when we call a function f() on an object, the same function is called whichever class in the hierarchy provided the declaration of f() used for the call and whichever class defined it. This chapter explains how to gain information about the total object given only the interface provided by a base class.

### 22.2 Class Hierarchy Navigation

A plausible use of the Ival_boxes defined in §21.2 would be to hand them to a system that controlled a screen and have that system hand objects back to the application program whenever some activity had occurred. We will refer to the combination of GUI library and operating system facilities that control the screen as the system. Objects passed back and forth between the system and the application are commonly referred to as widgets or controls. This is how many user interfaces work. From a language point of view, it is important that the system does not know about our Ival_boxes. The system’s interfaces are specified in terms of the system’s own classes and objects rather than our application’s classes. This is necessary and proper. However, it does have the unpleasant effect that we lose information about the type of objects passed to the system and later returned to us.

Recovering the “lost” type of an object requires us to somehow ask the object to reveal its type.

Any operation on an object requires us to have a pointer or reference of a suitable type for the object. Consequently, the most obvious and useful operation for inspecting the type of an object at run time is a type conversion that returns a valid pointer if the object is of the expected type and a null pointer if it isn’t. The dynamic_cast operator does exactly that. For example, assume that “the system” invokes my_event_handler() with a pointer to a BBwindow where an activity has occurred. Then it might invoke my application code using Ival_box’s do_something():

```
void my_event_handler(BBwindow* pw)
{
    if (auto pb = dynamic_cast<Ival_box*>(pw)) { // does pw point to an Ival_box?
        // ...
        int x = pb->get_value(); // use the Ival_box
        // ...
    }
    else { // ... oops! cope with unexpected event ... }
}
```

One way of explaining what is going on here is that dynamic_cast translates from the implementation-oriented language of the user-interface system to the language of the application. It is important to note what is not mentioned in this example: the actual type of the object. The object will be a particular kind of Ival_box, say, an Ival_slider, implemented by a particular kind of BBwindow, say, a BBslider. It is neither necessary nor desirable to make the actual type of the object explicit in this interaction between “the system” and the application. An interface exists to represent the essentials of an interaction. In particular, a well-designed interface hides inessential details.

Graphically, the action of pb=dynamic_cast<Ival_box*>(pw) can be represented like this:

![](img/998771956065977f4779cce408a47b13_656_0.png)
