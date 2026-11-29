![](bbox=[0.43, 0.13, 0.66, 0.34])

Figure 8.1 Subclassing MessageForwarder.

Here we've made the getFromAddress method protected in MessageForwarder rather than private. Then we override it in AnonymousMessageForwarder. In that class, it looks like this:

```
protected InternetAddress getFromAddress(Message message)
    throws MessagingException {
  String anonymousAddress = "anon-" + listAddress;
  return new InternetAddress(anonymousAddress);
}
```

What does that get us? Well, we've solved the problem, but we've added a new class to our system for some very simple behavior. Does it make sense to subclass a whole message-forwarding class just to change its "from" address? Not in the long term, but the thing that is nice is that it allows us to pass our test quickly. And when we have that test passing, we can use it to make sure that we preserve this new behavior when we decide that we want to change the design.

Programming by Difference

```
public void testAnonymous() throws Exception {
  MessageForwarder forwarder = new AnonymousMessageForwarder();
  forwarder.forwardMessage(makeFakeMessage());
  assertEquals("anon-member9@" + forwarder.getDomain(),
      expectedMessage.getFrom()[0].toString());
}
```

That almost seemed too easy. What's the catch? Well, here is it: If we use this technique repeatedly and we don't pay attention to some key aspects of our design, it starts to degrade rapidly. To see what can happen, let's consider another change. We want to forward messages to the mailing list recipients, but