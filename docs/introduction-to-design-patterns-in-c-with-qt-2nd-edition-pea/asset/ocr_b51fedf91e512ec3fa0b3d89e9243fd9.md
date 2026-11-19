> > **NOTE**
> If you define a `QObject`-derived class, build an application, realize that you need to add the `Q_OBJECT` macro to the class definition, and add it after the project was built with an old Makefile, you must then rerun qmake to update the Makefile.
> make is not smart enough to add the moc step on such files to your Makefile otherwise. A “clean rebuild” does not fix this problem usually. This is an issue that often causes headaches for inexperienced Qt developers. For more information about this error message, see Section C.3.1.

# ## 8.5 Signals and Slots

A `signal` is a message presented in a class definition like a `void` function declaration. It has a parameter list but no function body. A signal is part of the interface of a class. It looks like a function, but it is not invoked the same way—it is *emitted* by an object of that class.

A `slot` is usually a `void` member function. It can be called as a normal member function, or it can be invoked indirectly by the `QMetaObject` system.

A signal of one object can be *connected* to the slots of one or more objects, provided the objects exist and the parameter lists are assignment compatible from the `signal` to the slot.⁹ The syntax of the connect statement is

```
bool QObject::connect(const QObject *ptr,
                      SIGNAL(signalName(argumentList)),
                      receiverQObjectPointer,
                      SLOT("slotName(argumentList)")
                      optionalConnectionType);
```

Any `QObject` that has a signal can *emit* that signal. This produces indirect calls to all connected slots.

Arguments passed in the `emit` statement are accessible as parameters in the slot function, similar to a direct function call. The argument list is a way to transmit information from one object to another. The `optionalConnectionType` enables you to

> *When the lists are assignment compatible, this means that corresponding parameters must be compatible. In Qt, the slot must have at least as many parameters as the signal. The slot can ignore extra arguments.
> ⁹or SIGNAL—It is possible to connect one signal to another signal.