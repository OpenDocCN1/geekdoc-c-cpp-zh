supported by the `select()` function. This function does not encompass all the types of indication events, such as synchronization events that can be handled via the Win32 `WaitForMultipleObjects()` function [SchS95].

Both the single-method and multi-method dispatch interface strategies are implementations of the Hook Method [Free95] and Template Method [GoF95] patterns. Their intent is to provide well-defined hooks that can be specialized by applications and called back by lower-level dispatching code. This allows application programmers to define concrete event handlers using inheritance and polymorphism.

+   2 Define the reactor interface. The reactor's interface is used by applications to register or remove event handlers and their associated handles, as well as to invoke the application's event loop. The reactor interface is often accessed via a Singleton [GoF95] because a single reactor is often sufficient for each application process.

To shield applications from complex and non-portable demultiplexing and dispatching operating system platform mechanisms, the Reactor pattern can use the Bridge pattern [GoF95]. The reactor interface corresponds to the abstraction participant in the Bridge pattern, whereas a platform-specific reactor instance is accessed internally via a pointer, in accordance with the implementation hierarchy in the Bridge pattern.

The reactor interface in our logging server defines an abstraction for registering and removing event handlers, and running the application's event loop reactively:

```
class Reactor {
public:
  // Methods that register and remove <Event_Handler>s
  // of particular <Event_Type>s on a <HANDLE>.
  virtual void register_handler
    (Event_Handler *eh, Event_Type et) = 0;

  virtual void register_handler
    (Event_Handler *eh, Event_Type et) = 0;

  virtual void remove_handler
    (Event_Handler *eh, Event_Type et) = 0;

  virtual void remove_handler
    (HANDLE h, Event_Type et) = 0;

  // Entry point into the reactive event loop. The
  // <timeout> can bound time waiting for events.
  void handle_events (Time_Value *timeout = 0);
};
```