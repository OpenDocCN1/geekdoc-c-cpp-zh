```
// Define a singleton access point.
static Reactor *instance ();
private:
// Use the Bridge pattern to hold a pointer to
// the <the_Reactor_Implementation>.
Reactor_Implementation *reactor_impl_;
};
```

A typical reactor interface also defines a pair of overloaded methods, which we call register_handler (), that allow applications to register handlers and event handlers at run-time with the reactor's internal demultiplexing table described in implementation activity 3.3 (193). In general, the method for registering event handlers can be defined using either or both of the following signatures:

+   Two parameters. In this design, one parameter identifies the event handler and another that indicates the type of indication event(s) the event handler has registered to process. The method's implementation uses 'double-dispatching' [GoF95] to obtain a handle by calling back to an event handler method get_handle (). The advantage of this design is that the 'wrong' handle cannot be associated with an event handler accidentally.

The following code fragment illustrates how double-dispatching is used in the reactor_handler () implementation:

```
void Select_Reactor_Implementation::register_handler
    (Event_Handler *event_handler,
     Event_Type event_type)
{
    // Double-dispatch to obtain the <HANDLE>.
    HANDLE handle = event_handler->get_handle ();
    // ...
}
```

+   Three parameters. In this design a third parameter is used to pass the handle explicitly. Although this design can be more error-prone than the two-parameter signature, it allows an application to register the same event handler for multiple handles, which may help to conserve memory.

Both types of registration methods store their parameters into the appropriate demultiplexing table, as indicated by the handle.

The reactor interface also defines two other overloaded methods, which we call remove_handler (), that can be used to remove an event handler from a reactor. For example, an application may no longer want to process one or more types of indication events on a