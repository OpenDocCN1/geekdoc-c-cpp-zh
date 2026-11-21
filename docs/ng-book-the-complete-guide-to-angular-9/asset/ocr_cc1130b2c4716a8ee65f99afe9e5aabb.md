# # Emitting Custom Events

Let's say we want to create a component that emits a custom event, like click or mousedown above. To create a custom output event we do three things:

+   1. Specify outputs in the @Component configuration
+   2. Attach an EventEmitter to the output property
+   3. Emit an event from the EventEmitter, at the right time

> Perhaps EventEmitter is unfamiliar to you. Don't panic! It's not too hard. An EventEmitter is an object that helps you implement the Observer Pattern". That is, it's an object that will:
> 
> 1. maintain a list of subscribers and
> 2. publish events to them.

That's it.

Here's a short and sweet example of how you can use EventEmitter

```
let ee = new EventEmitter(); ee.subscribe((name: string) => console.log(hello ${name})); ee.emit("Nate");
// -> "Hello Nate"
```

When we assign an EventEmitter to an output Angular automatically subscribes for us. You don't need to do the subscription yourself (though in a special situation you could add your own subscriptions, if you want to).

Here's an example of how we write a component that has outputs: