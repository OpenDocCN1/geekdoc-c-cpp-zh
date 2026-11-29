
```
assertEquals("anon-members@" + forwarder.getDomain(),
        expectedMessage.getFrom()[0].toString());
    }
```

Currently, this test passes. AnonymousMessageForwarder overrides the getFrom method from MessageForwarder. What if we alter the getFrom method in MessageForwarder like this:

```
private InternetAddress getFromAddress(Message message)
    throws MessagingException {
    String fromAddress = getDefaultFrom();
    if (configuration.getProperty("anonymous").equals("true")) {
        fromAddress = "anon-members@" + domain;
    }
    else {
        Address[] from = message.getFrom();
        if (from != null && from.length > 0) {
            fromAddress = from[0].toString();
        }
    }
    return new InternetAddress(fromAddress);
}
```

Now we have a getFrom method in MessageForwarder that should be able to handle the anonymous case and the regular case. We can verify this by commenting out the override of getFrom in AnonymousMessageForwarder and seeing if the tests pass:

```
public class AnonymousMessageForwarder extends MessageForwarder
/*
protected InternetAddress getFromAddress(Message message)
    throws MessagingException {
    String anonymousAddress = "anon-" + listAddress;
    return new InternetAddress(anonymousAddress);
}
*/
}
```

Sure enough, they do.

We don't need the AnonymousMessageForwarder class any longer, so we can delete it. Then we have to find each place that we create an AnonymousMessageForwarder and replace its constructor call with a call to the constructor that accepts a properties collection.

We can use the properties collection to add the new feature also. We can have a property that enables the off-list recipient feature.

Are we done? Not really. We've made the getFrom method on MessageForwarder a little messy, but because we have tests, we can very quickly do an extract method to clean it up a little. Right now it looks like this:

```
private InternetAddress getFromAddress(Message message)
    throws MessagingException {
    String fromAddress = getDefaultFrom();
    if (configuration.getProperty("anonymous").equals("true")) {
        fromAddress = "anon-members@" + domain;
    }
    else {
        Address[] from = message.getFrom();
        if (from != null && from.length > 0) {
            fromAddress = from[0].toString();
        }
    }
    return new InternetAddress(fromAddress);
}
```

After some refactoring, it looks like this:

```
private InternetAddress getFromAddress(Message message)
    throws MessagingException {
    String fromAddress = getDefaultFrom();
    if (configuration.getProperty("anonymous").equals("true")) {
        return getAnonymousFrom();
    }
    else {
        return from = getFrom(message);
    }
    return new InternetAddress(fromAddress);
}
```

That's a little cleaner but the anonymous mailing and off-list recipient features are folded into the MessageForwarder now. This is bad in light of the Single Responsibility Principle (246)? It can be. It depends on how large the code related to a responsibility gets and how tangled it is with the rest of the code. In this case, determining whether the list is anonymous isn't that big of a deal. The property approach allows us to move on in a nice way. What can we do when there are many properties and the code of the MessageForwarder starts to get littered with conditional statements? One thing we can do is start to use a class rather than a properties collection. What if we created a class called MailingConfiguration and let it hold the properties collection? (See Figure 8.3.)

![](img/2c3232c7e7bbc3c19011dd22ad42a873_122_0.png)

### Figure 8.3 Delegating to MailingConfiguration.

Looks nice, but isn't this overkill? It looks like the MailingConfiguration just does the same things that properties collection does.

What if we decided to move getFromAddress to the MailingConfiguration class? The MailingConfiguration class could accept a message and decide what “from” address to return. If the configuration is set up for anonymity, it would return the anonymous mailing “from” address. If it isn’t, it could not take the first address from the message and return it. Our design would be as it appears in Figure 8.4. Notice that we don’t have to move our method to get and set properties any longer. MailingConfiguration now supports higher-level functionality.

![](img/2c3232c7e7bbc3c19011dd22ad42a873_122_1.png)

## Programming by Difference

### Figure 8.4 Moving behavior to MailingConfiguration.

We could also start to add other methods to MailingConfiguration. For instance, if we wanted to implement that off-list recipients feature, we can add a method named buildRecipientList on the MailingConfiguration and let the MessageForwarder use it, as shown in Figure 8.5.

![](img/2c3232c7e7bbc3c19011dd22ad42a873_122_2.png)

### Figure 8.5 Moving more behavior to MailingConfiguration.

With these changes, the name of the class isn't as nice as it was. A configuration is usually a rather passive thing. This class actively builds and modifies data for MessageForwarders at their request. If there isn't another class with the same name in the system already, the name MailingList might be a good fit. MessageForwarders ask mailing lists to calculate from addresses and build recipient lists. We can say that it is the responsibility of a mailing list to determine how messages are altered. Figure 8.6 shows our design after the renaming.

![](img/2c3232c7e7bbc3c19011dd22ad42a873_123_0.png)

### Figure 8.6 MailingConfiguration renamed as MailingList.

> There are many powerful refactorings, but Rename Class is the most powerful. It changes the way people see code and lets them notice possibilities that they might not have considered before.

Programming by Difference is a useful technique. It allows us to make changes quickly, and we can use tests to move to a cleaner design. But to do it well, we have to look out for a couple of “gotchas.” One of them is Liskov substitution principle (LSP) violation.

## The Liskov Substitution Principle

There are some subtle errors that we can cause when we use inheritance. Consider the following code:

```
public class Rectangle
{
    ...
    public Rectangle(int x, int y, int width, int height) { }
    public void setWidth(int width) { ... }
    public void setHeight(int height) { ... }
    public int getArea() { ... }
}
```

We have a Rectangle class. Can we create a subclass named Square?

```
public class Square extends Rectangle
{
 ...
 public Square(int x, int y, int width) { ... }
 ...
}
```

Square inherits the setWidth and setHeight methods of Rectangle. What should the area be when we execute this code:

```
Rectangle r = new Square();
r.setWidth(3);
r.setHeight(4);
```

If the area is 12, the Square really isn't a square is it? We could override setWidth and setHeight so that they can keep the Square "square". We could have setWidth and setHeight both modify the width variable in squares, but that could lead to some counterintuitive results. Anyone who expects that all rectangles will have an area of 12 when their width is set to 3 and their height is set to 4 is in for a surprise. They'd get 16 instead.

This is a classic example of a Liskov Substitution Principle (LSP) violation. Objects of subclasses should be substitutable for objects of their superclasses throughout our code. If they aren't we could have silent errors in our code.

The LSP implies that clients of a class should be able to use objects of a subclass without having to know that they are objects of a subclass. There aren't any mechanical ways to completely avoid LSP violations. Whether a class is LSP conformant depends upon the clients that it has and what they expect. However, some rules of thumb help:

- 1. Whenever possible, avoid overriding concrete methods.
- 2. If you do, see if you can call the method you are overriding in the overriding method.

Wait, we didn't do those things in the MessageForwarder. In fact, we did the opposite. We overrode a concrete method in a subclass (AnonymousMessageForwarder). What's the big deal?

Here's the issue: When we override concrete methods as we did when we override the getFromAddress of MessageForwarder in AnonymousMessageForwarder, we could be changing the meaning of some of the code that uses MessageForwarders. If there are references to MessageForwarder scattered throughout our application and we set one of them to an AnonymousMessageForwarder, people who are using it might think that it is a simple MessageForwarder and that it gets the "from" address from the message it's processing and uses it when it processes messages. Would it
