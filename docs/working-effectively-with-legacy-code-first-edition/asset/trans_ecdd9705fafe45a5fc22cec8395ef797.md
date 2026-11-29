

accepts a string and an output stream. The method then writes the string to the stream and finishes up by writing a null.

```java
void writeField(OutputStream outputStream, String field) {
    outputStream.write(field.getBytes());
    outputStream.write('\000');
}
```

## 决定从哪里开始

当我们进行一系列重构以消除重复时，根据起点的不同，最终可能会得到不同的结构。例如，假设我们有一个这样的方法：

```java
void c() { aa(); a0(); b0(); b0(); b0(); b0(); }
```

它可以分解为这样：

```java
void c() { aa(); b0(); a0(); bb(); }
```

或者这样：

```java
void c() { a0(); ab0(); ab0(); b0(); }
```

那么，我们应该选择哪个呢？事实是，从结构上来说，这没什么区别。这两种分组都比原来的好，如果需要，我们可以将它们重构为另一种分组。这些都不是最终决定。我可以通过关注我会使用的名称来决定。如果我能为对a()的两次重复调用找到一个名称，在上下文中，这比为对a()的调用后跟对b()的调用找到一个名称更有意义，那么我会使用它。

我使用的另一个启发式方法是从小处着手。如果我能消除微小的重复片段，我会先做那些，因为这通常能让大局更清晰。

当我们有了那个方法后，可以替换每一对字符串/null写入，并定期运行测试以确保没有弄坏任何东西。以下是更改后的LoginCommand的write方法：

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

这解决了LoginCommand类的问题，但对AddEmployeeCmd类没有任何帮助。AddEmployeeCmd的write方法中也有类似的重复字符串/null写入序列。因为两个类都是命令，我们可以为它们引入一个名为Command的超类。有了它之后，我们可以将writeField上移到超类中，以便两个命令都可以使用它（参见图21.2）。

![](img/2c3232c7e7bbc3c19011dd22ad42a873_296_0.png)

图21.2 命令层次结构。

现在我们可以回到AddEmployeeCmd，用对writeField的调用替换其字符串/null写入。完成后，AddEmployeeCmd的write方法如下所示：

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

LoginCommand的write方法如下所示：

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

代码稍微干净了一些，但我们还没完成。AddEmployeeCmd和LoginCommand的write方法具有相同的形式：写入头部、大小和命令字符；然后写入一堆字段；最后，写入尾部。如果我们可以提取差异（即写入字段），我们最终会得到一个LoginCommand的write方法，如下所示：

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

以下是提取的writeBody：

```java
private void writeBody(OutputStream outputStream)
    throws Exception {
    writeField(outputStream, userName);
    writeField(outputStream, password);
}
```

AddEmployeeCmd的write方法看起来完全一样，但其writeBody如下所示：

```java
private void writeBody(OutputStream outputStream) throws Exception {
    writeField(outputStream, name);
    writeField(outputStream, address);
    writeField(outputStream, city);
    writeField(outputStream, state);
    writeField(outputStream, yearlySalary);
}
```

> 当两个方法看起来大致相同时，将差异提取到其他方法中。这样做时，你通常可以使它们完全相同并删除其中一个。

两个类的write方法看起来完全一样。我们能将write方法上移到Command类中吗？暂时不能。尽管两个write看起来相同，但它们使用各自类中的数据：header、footer和commandChar。如果我们要尝试创建一个单一的write方法，它将不得不从子类中调用方法来获取这些数据。让我们来看看AddEmployeeCmd和LoginCommand中的变量：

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

两个类都有大量共同数据。我们可以将header、footer、SIZE_LENGTH和CMD_BYTE_LENGTH上移到Command类，因为它们都有相同的值。我将暂时将它们设为protected，以便我们可以重新编译和测试：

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

现在，两个子类中只剩下commandChar变量。它们各自的值不同。处理这种情况的一种简单方法是在Command类中引入一个抽象getter：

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

现在，我们可以用getCommandChar的覆盖来替换每个子类中的commandChar变量：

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

好了，现在可以安全地上移write方法了。一旦我们这样做，最终会得到一个如下所示的Command类：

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

