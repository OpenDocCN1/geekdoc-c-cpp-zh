
accepts a string and an output stream. The method then writes the string to the stream and finishes up by writing a null.

```java
void writeField(OutputStream outputStream, String field) {
    outputStream.write(field.getBytes());
    outputStream.write('\000');
}
```

## Deciding Where to Start

When we go through a series of refactorings to remove duplication, we can end up with different structures, depending on where we start. For instance, imagine that we have a method like this:

```java
void c() { aa(); a0(); b0(); b0(); b0(); b0(); }
```

It can be broken down like this:

```java
void c() { aa(); b0(); a0(); bb(); }
```

or like this:

```java
void c() { a0(); ab0(); ab0(); b0(); }
```

So, which should we choose? The truth is, it doesn't make much difference structurally. Both groupings are better than what we had, and we can refactor them into the other grouping, if we need to. These aren't final decisions. I can decide by paying attention to the names that I would use. If I can find a name for two repeated calls to a(), that makes more sense, in context, than a name for a call to a() followed by a call to b(), then I'll use it.

Another heuristic that I use is to start small. If I can remove tiny pieces of duplication, I do those first because often it makes the big picture clearer.

When we have that method, we can replace each pair of string/null writes, running our tests periodically to make sure we haven't broken anything. Here is the write method of LoginCommand after the change:

```java
public void write(OutputStream outputStream)
    throws Exception {
    outputStream.write(header);
    outputStream.write(getSize());
    outputStream.write(commandChar);
    outputStream.write(commandName);
    writeField(outputStream, userName);
    writeField(outputStream, passwd);
    outputStream.write(footer);
}
```

That takes care of the problem for the LoginCommand class, but it doesn't do a thing for us in the AddEmployeeCmd class. AddEmployeeCmd has similar repeating sequences of string/null writes in its write method also. Because both classes are commands, we can introduce a superclass for them called Command. When we have it, we can pull writeField up into the superclass so that it can be used in both commands (see Figure 21.2).

![](img/2c3232c7e7bbc3c19011dd22ad42a873_296_0.png)

Figure 21.2 Command hierarchy.

We can go back over to AddEmployeeCmd now and replace its string/null writes with calls to writeField. When we're done, the write method for AddEmployeeCmd looks like this:

```java
public void write(OutputStream outputStream)
    throws Exception {
    outputStream.write(header);
    outputStream.write(getSize());
    outputStream.write(commandChar);
    writeField(outputStream, name);
    writeField(outputStream, command);
    writeField(outputStream, address);
    writeField(outputStream, city);
    writeField(outputStream, state);
    writeField(outputStream, yearlySalary);
    outputStream.write(footer);
}
```

The write for LoginCommand looks like this:

```java
public void write(OutputStream outputStream)
    throws Exception {
    outputStream.write(header);
    outputStream.write(getSize());
    outputStream.write(commandChar);
    writeField(outputStream, userName);
    writeField(outputStream, passwd);
    outputStream.write(footer);
}
```

The code is a little cleaner, but we're not done yet. The write methods for AddEmployeeCmd and LoginCommand have the same form: write the header, the size, and the command char; then write a bunch of fields; and, finally, write the footer. If we can extract the difference, writing the fields, we end up with a LoginCommand write method that looks like this:

```java
public void write(OutputStream outputStream)
    throws Exception {
    outputStream.write(header);
    outputStream.write(getSize());
    outputStream.write(commandChar);
    writeBody(outputStream);
    outputStream.write(footer);
}
```

Here is the extracted writeBody:

```java
private void writeBody(OutputStream outputStream)
    throws Exception {
    writeField(outputStream, userName);
    writeField(outputStream, password);
}
```

The write method for AddEmployeeCmd looks exactly the same, but its writeBody looks like this:

```java
private void writeBody(OutputStream outputStream) throws Exception {
    writeField(outputStream, name);
    writeField(outputStream, address);
    writeField(outputStream, city);
    writeField(outputStream, state);
    writeField(outputStream, yearlySalary);
}
```

> When two methods look roughly the same, extract the differences to other methods. When you do that, you can often make them exactly the same and get rid of one.

The write methods for both classes look exactly the same. Can we move the write method up into the Command class? Not yet. Even though both writes look the same, they use data from their classes: header, footer, and commandChar. If we are going to try to make a single write method, it would have to call methods from the subclasses to get that data. Let's take a look at the variables in AddEmployeeCmd and LoginCommand:

```java
public class AddEmployeeCmd extends Command {
    String name;
    String address;
    String city;
    String state;
    String yearlySalary;

    private static final byte[] header
        = {(byte)0xd6, (byte)0xad};
    private static final byte[] commandChar = {0x02};
    private static final byte[] footer
        = {(byte)0xbd, (byte)0xef};
    private static final int SIZE_LENGTH = 1;
    private static final int CMD_BYTE_LENGTH = 1;
    ...
}
```

```java
public class LoginCommand extends Command {
    private String userName;
    private String password;
    private static final byte[] header
        = {(byte)0xd6, (byte)0xad};
    private static final byte[] commandChar = {0x01};
    private static final byte[] footer
        = {(byte)0xbd, (byte)0xef};
    private static final int SIZE_LENGTH = 1;
    private static final int CMD_BYTE_LENGTH = 1;
    ...
}
```

Both classes have a lot of common data. We can pull header, footer, SIZE_LENGTH, and CMD_BYTE_LENGTH up to the Command class because they all have the same values. I'm going to make them protected temporarily so that we can recompile and test:

```java
public class Command {
    protected static final byte[] header
        = {(byte)0xd6, (byte)0xad};
    protected static final byte[] footer
        = {(byte)0xbd, (byte)0xef};
    protected static final int SIZE_LENGTH = 1;
    protected static final int CMD_BYTE_LENGTH = 1;
    ...
}
```

Now we're left with the commandChar variable in both subclasses. It has a different value for each of them. One simple way of handling this is to introduce an abstract getter on the Command class:

```java
public abstract class Command {
    protected static final byte[] header
        = {(byte)0xd6, (byte)0xad};
    protected static final byte[] footer
        = {(byte)0xbd, (byte)0xef};
    protected static final int SIZE_LENGTH = 1;
    protected static final int CMD_BYTE_LENGTH = 1;

    protected abstract char[] getCommandChar();
    ...
}
```

Now we can replace the commandChar variables on each subclass with a getCommandChar override:

```java
public class AddEmployeeCmd extends Command {
    protected char[] getCommandChar() {
        return new char[] { 0x02 };
    }
    ...
}
```

```java
public class LoginCommand extends Command {
    protected char[] getCommandChar() {
        return new char[] { 0x01 };
    }
    ...
}
```

Okay, now, it is safe to pull up the write method. Once we do, we end up with a Command class that looks like this:

```java
public class Command {
    protected static final byte[] header
        = {(byte)0xd6, (byte)0xad};
    protected static final byte[] footer
        = {(byte)0xbd, (byte)0xef};
    protected static final int SIZE_LENGTH = 1;
    protected static final int CMD_BYTE_LENGTH = 1;
    protected abstract char[] getCommandChar();
    protected abstract void writeBody(OutputStream outputStream);
    protected void writeField(OutputStream outputStream,
        String field)
    {
        outputStream.write(field.getBytes());
        outputStream.write(0x00);
    }
    public void write(OutputStream outputStream)
    throws Exception {
        outputStream.write(header);
        outputStream.write(getSize());
        outputStream.write(getCommandChar());
        writeBody(outputStream);
        outputStream.write(footer);
    }
}
```
