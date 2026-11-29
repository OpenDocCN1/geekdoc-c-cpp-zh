```
```java
protected abstract char [] getCommandChar();
...
}
```
```

Now we can replace the commandChar variables on each subclass with a getCommandChar override:

```
```java
public class AddEmployeeCmd extends Command {
    protected char [] getCommandChar() {
        return new char [] { 0x02};
    }
    ...
}
```
```

```
```java
public class LoginCommand extends Command {
    protected char [] getCommandChar() {
        return new char [] { 0x01};
    }
    ...
}
```
```

Okay, now, it is safe to pull up the write method. Once we do, we end up with a Command class that looks like this:

```
```java
public class Command {
    protected static final byte[] header
        = (byte)0xde, (byte)0xad;
    protected static final byte[] footer
        = (byte)0xbe, (byte)0xef;
    protected static final int SIZE_LENGTH = 1;
    protected static final int CMD_BYTE_LENGTH = 1;
    protected abstract char [] getCommandChar();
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
        outputStream.write(commandChar);
        writeBody(outputStream);
        writeStream.write(footer);
    }
}
```
```