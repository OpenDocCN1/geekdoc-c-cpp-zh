```
code/redux/redux-chat/tutorial/06-store-w-subscribe.ts

class Store<T> {
  private state: T;
  private _listeners: ListenerCallback[] = [];
}
```

Now we want to be able to add to that list of _listeners with a subscribe function:

```
code/redux/redux-chat/tutorial/06-store-w-subscribe.ts

subscribe(listener: ListenerCallback): UnsubscribeCallback {
  this._listeners.push(listener);
  return () => { // returns an "unsubscribe" function
    this._listeners = this._listeners.filter(l => l !== listener);
  };
}
```

subscribe accepts a ListenerCallback (i.e. a function with no arguments and no return value) and returns an UnsubscribeCallback (the same signature). Adding the new listener is easy: we push it on to the _listeners array.

The return value is a function which will update the list of _listeners to be the list of _listeners without the listener we just added. That is, it returns the UnsubscribeCallback that we can use to remove this listener from the list.

# Notifying our Listeners

Whenever our state changes, we want to call these listener functions. What this means is, whenever we dispatch a new action, whenever the state changes, we want to call all of the listeners:

```
code/redux/redux-chat/tutorial/06-store-w-subscribe.ts

dispatch(action: Action): void {
  this._state = this.reducer(this._state, action);
  this._listeners.forEach((listener: ListenerCallback) => listener());
}
```

# The Complete Store

We'll try this out below, but before we do that, here's the complete code listing for our new Store: