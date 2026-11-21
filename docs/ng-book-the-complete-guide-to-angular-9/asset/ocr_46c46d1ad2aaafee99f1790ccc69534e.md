To do this we can implement the Observer pattern - that is, we'll register a callback function that will subscribe to all changes.

Here's how we want it to work:

+   1. We will register a listener function using subscribe
+   2. When dispatch is called, we will iterate over all listeners and call them, which is the notification that the state has changed.

# Registering Listeners

Our listener callbacks are going to be a function that takes no arguments. Let's define an interface that makes it easy to describe this:

```
code/redux/redux-chat/tutorial/06-store-w-subscribe.ts

interface ListenerCallback {
  (): void;
}
```

After we subscribe a listener, we might want to unsubscribe as well, so lets define the interface for an unsubscribe function as well:

```
code/redux/redux-chat/tutorial/06-store-w-subscribe.ts

interface UnsubscribeCallback {
  (): void;
}
```

Not much going on here - it's another function that takes no arguments and has no return value. But by defining these types it makes our code clearer to read.

Our store is going to keep a list of ListenerCallbacks let's add that to our Store: