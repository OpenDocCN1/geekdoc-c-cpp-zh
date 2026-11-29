# Subclass and Override Method

Subclass and Override Method is a core technique for breaking dependencies in object-oriented programs. In fact, many of the other dependency-breaking techniques in this chapter are variations on it.

The central idea of Subclass and Override Method is that you can use inheritance in the context of a test to nullify behavior that you don't care about or get access to behavior that you do care about.

Let's take a look at a method in a little application:

```
class MessageForwarder {
    private Message createForwardMessage(Session session,
        Message message)
        throws MessagingException, IOException {
        MineMessage forward = new MineMessage(session);
        forward.setFrom (getFromAddress (message));
        forward.setReplyTo (
            new Address [] {
                new InternetAddress (ListAddress));
            });
        forward.addRecipients (Message.RecipientType.TO,
            listAddress);
        forward.addRecipients (Message.RecipientType.BCC,
            getMailListAddresses ());
        forward.setSubject (
            transformSubject (message.getSubject ()));
        forward.setSentDate (message.getSentDate ());
        forward.addHeader (LOOP_HEADER, listAddress);
        buildForwardContent(message, forward);
        return forward;
    }
    ...
}
```

MessageForwarder has a quite a few methods that aren't shown here. One of the public methods calls this private method, createForwardMessage, to build up a new message. Let's suppose that we don't want to have a dependency on the MineMessage class when we are testing. It uses a variable named session, and we will not have a real session when we are testing. If we want to separate out the dependency on MineMessage, we can make createForwardMessage protected and override it in a new subclass that we make just for testing:

```
class TestingMessageForwarder extends MessageForwarder
{
    protected Message createForwardMessage(Session session,
        Message message) {
```