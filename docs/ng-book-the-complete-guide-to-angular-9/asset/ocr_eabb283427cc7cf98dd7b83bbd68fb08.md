# ChatWindowComponent onEnter

In our view, we want to send the message in two scenarios

+   1. the user hits the "Send" button or
+   2. the user hits the Enter (or Return) key.

Let's define a function that will handle both events:

```
code/redux/react-chat/src/app/chat-window/chat-window.component.ts

onEnter(event: any): void {
  this.sendMessage();
  event.preventDefault();
}
```

![](bbox=[0.102, 0.455, 0.155, 0.505])

We create this onEnter event handler as a separate function from sendMessage because onEnter will accept an argument and then call event.preventDefault(). This way we could call sendMessage in scenarios other than in response to a browser event. In this case, we're not really calling sendMessage in any other situation, but I find that it's nice to separate the event handler from the function that 'does the work'.

That is, a sendMessage function that also 1. requires an event to be passed to it and 2. handles that event feels like a function that may be handling too many concerns.

Now that we've handled the controller code, let's look at the template

# ChatWindowComponent template

We start our template by opening the panel tags: and showing the chat name in the header: