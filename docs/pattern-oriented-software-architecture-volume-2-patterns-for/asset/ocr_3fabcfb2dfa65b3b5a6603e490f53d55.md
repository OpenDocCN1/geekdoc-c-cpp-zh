synchronized access to the value, or to the error status if the method call fails.

The Method construct allows two-way asynchronous invocations [ARSK00] that return a value to the client. When a servant completes the method execution, it acquires a write lock on the future and updates the future with its result. Any client threads that are blocked waiting for the result are awakened and can access the result concurrently. A future can be garbage-collected after the writer and all readers threads no longer reference it. In languages like C++, which do not support garbage collection, futures can be reclaimed when they are no longer in use via idioms like Counted Pointer [POSA1].

+   In our gateway example the get() method invoked on the MQ_Proxy ultimately results in the Get::call() method being dispatched by the MQ_Scheduler, as shown in implementation activity 2 (378). The MQ_Proxy::get() method returns a value, therefore a Message_Future is returned to the client that calls it:

```
class Message_Future {
public:
// Binds <this> and <f> to the same <Msg_Future_Imp.>
// Message_Future (const Message_Future &f);
// Initializes <Message_Future_Implementation> to
// point to <message> m immediately.
Message_Future (const Message &message);
// Creates a <Msg_Future_Imp.>
// Message_Future ();
// Binds <this> and <f> to the same
// <Msg_Future_Imp.>, which is created if necessary.
void operator= (const Message_Future &f);
// Block up to <timeout> time waiting to obtain result
// of an asynchronous method invocation. Throws
// <System_Ex> exception if <timeout> expires.
// Message result (Time_Value *timeout = 0) const;
private:
// <Message_Future_Implementation> uses the Counted
// Pointer idiom.
Message_Future_Implementation *future_impl_;
};
```

The Message_Future is implemented using the Counted Pointer idiom [POSA1]. This idiom simplifies memory management for