

请注意，我们不得不为 writeBody 引入一个抽象方法，并将其上移到 Command 类中（参见图 21.3）。

![](img/2c3232c7e7bbc3c19011dd22ad42a873_300_0.png)

图 21.3 上移 writeField。

将 write 方法上移后，每个子类中仅剩下的内容是 getSize 方法、getCommandChar 方法和构造函数。以下是 LoginCommand 类的代码：

```
public class LoginCommand extends Command {
    private String userName;
    private String password;

    public LoginCommand(String userName, String passwd) {
        this.userName = userName;
        this.passwd = passwd;
    }

    protected char [] getCommandChar() {
        return new char [] { 0x01};
    }

    protected int getSize() {
        return header.length +
               SIZE_LENGTH + CMD_BYTE_LENGTH +
               footer.length + userName.getBytes().length + 1 +
               passwd.getBytes().length + 1;
    }
}
```

这是一个相当精简的类。AddEmployeeCmd 看起来也很相似。它有一个 getSize 方法和一个 getCommandChar 方法，除此之外没什么别的。让我们更仔细地看看 getSize 方法：

以下是 LoginCommand 的实现：

```
protected int getSize() {
    return header.length + SIZE_LENGTH +
           CMD_BYTE_LENGTH + footer.length +
           userName.getBytes().length + 1 +
           passwd.getBytes().length + 1;
}
```

以下是 AddEmployeeCmd 的实现：

```
private int getSize() {
    return header.length + SIZE_LENGTH +
           CMD_BYTE_LENGTH + footer.length +
           name.getBytes().length + 1 +
           address.getBytes().length + 1 +
           city.getBytes().length + 1 +
           state.getBytes().length + 1 +
           yearlySalary.getBytes().length + 1;
}
```

相同点和不同点是什么？看起来它们都添加了 header、size length、命令字节长度和 footer 长度。然后它们添加各自字段的大小。如果我们提取计算方式不同的部分：即字段的大小，会怎样呢？我们将生成的方法命名为 getBodySize()。

```
private int getSize() {
    return header.length + SIZE_LENGTH
           + CMD_BYTE_LENGTH + footer.length + getBodySize();
}
```

如果这样做，每个方法中的代码都会相同。我们将所有预订数据的大小相加，然后添加 body 的大小，即所有字段大小的总和。这样做之后，我们可以将 getSize 上移到 Command 类中，并在每个子类中为 getBodySize 提供不同的实现（参见图 21.4）。

![](img/2c3232c7e7bbc3c19011dd22ad42a873_302_0.png)

图 21.4 上移 getSize。

让我们看看现在的状况。我们在 AddEmployeeCmd 中有以下 getBodySize 的实现：

```
protected int getBodySize() {
  return name.getBytes().length + 1 +
         address.getBytes().length + 1 +
         city.getBytes().length + 1 +
         state.getBytes().length + 1 +
         yearlySalary.getBytes().length + 1;
}
```

这里我们忽略了一些相当明显的重复代码。虽然规模不大，但让我们一丝不苟地将其完全删除：

```
protected int getFieldSize(String field) {
  return field.getBytes().length + 1;
}
```

```
protected int getBodySize() {
  return getFieldSize(name) +
         getFieldSize(address) +
         getFieldSize(city) +
         getFieldSize(state) +
         getFieldSize(yearlySalary);
}
```

### 初步步骤

如果将 getFieldSize 方法上移到 Command 类，我们也可以在 LoginCommand 的 getBodySize 方法中使用它：

```
protected int getBodySize() {
  return getFieldSize(name) + getFieldSize(password);
}
```

这里还有更多重复吗？其实有，但只是少量。LoginCommand 和 AddEmployeeCmd 都接受一组参数，获取它们的大小并将其写出。除了 commandChar 变量外，这构成了两个类之间所有剩余的差异：如果我们通过稍微泛化来消除重复，会怎样呢？如果我们在基类中声明一个列表，可以在每个子类的构造函数中向其中添加元素，如下所示：

```
class LoginCommand extends Command
{
    ...
    public LoginCommand(String name, String password) {
        fields.add(name);
        fields.add(password);
    }
    ...
}
```

当我们在每个子类中向 fields 列表添加元素时，可以使用相同的代码来获取 body 大小：

```
int getBodySize() {
    int result = 0;
    for(Iterator it = fields.iterator(); it.hasNext(); ) {
        String field = (String)it.next();
        result += getFieldSize(field);
    }
    return result;
}
```

同样，writeBody 方法可以如下所示：

```
void writeBody(OutputStream outputStream) {
    for(Iterator it = fields.iterator(); it.hasNext(); ) {
        String field = (String)it.next();
        writeField(outputStream, field);
    }
}
```

我们可以将这些方法上移到超类。完成此操作后，我们就真正消除了所有重复。以下是 Command 类的样子。为了更合理，我们将不再在子类中访问的所有方法都设为 private：

```
public class Command {
    private static final byte[] header
        = {(byte)0xde, (byte)0xad};
    private static final byte[] footer
        = {(byte)0xbe, (byte)0xef};
    private static final int SIZE_LENGTH = 1;
    private static final int CMD_BYTE_LENGTH = 1;
```

```
protected List fields = new ArrayList();
protected abstract char [] getCommandChar();

private void writeBody(OutputStream outputStream) {
    for(Iterator it = fields.iterator(); it.hasNext(); ) {
        String field = (String)it.next();
        writeField(outputStream, field);
    }
}
```

```
private int getFieldSize(String field) {
    return field.getBytes().length + 1;
}
```

```
private int getBodySize() {
    int result = 0;
    for(Iterator it = fields.iterator(); it.hasNext(); ) {
        String field = (String)it.next();
        result += getFieldSize(field);
    }
    return result;
}
```

```
private int getSize() {
    return header.length + SIZE_LENGTH
        + CMD_BYTE_LENGTH + footer.length
        + getBodySize();
}
```

```
private void writeField(OutputStream outputStream,
    String field) {
    outputStream.write(field.getBytes());
    outputStream.write(0);
}
```

```
public void write(OutputStream outputStream)
    throws Exception {
    outputStream.write(header);
    outputStream.write(header);
    outputStream.write(getSize());
    outputStream.write(commandChar);
    writeBody(outputStream);
    outputStream.write(footer);
}
```

LoginCommand 和 AddEmployeeCmd 类现在变得非常精简：

```
public class LoginCommand extends Command {
    public LoginCommand(String userName, String passwd) {
        fields.add(userName);
```

```
fields.add(passwd);
}

protected char [] getCommandChar() {
    return new char [] { 0x01};
}
}

public class AddEmployeeCmd extends Command {
    public AddEmployeeCmd(String name, String address,
        String city, String state,
        int year, String salary) {
        fields.add(name);
        fields.add(address);
        fields.add(city);
        fields.add(state);
        fields.add(Integer.toString(year));
        fields.add(salary);
    }

    protected char [] getCommandChar() {
        return new char [] { 0x02 };
    }
}
```

图 21.5 是一个 UML 图，展示了我们最终的结果。

![](img/2c3232c7e7bbc3c19011dd22ad42a873_305_0.png)

图 21.5 带有上移重复代码的 Command 类层次结构。

好吧，那么我们现在处于什么位置？我们移除了如此多的重复代码，以至于这些类只剩下空壳。所有功能都在 Command 类中。事实上，值得思考的是，我们是否真的需要为这两个命令分别设立独立的类。有哪些替代方案？

我们可以消除子类，并向 Command 类添加一个静态方法，以便发送命令：

```
List arguments = new ArrayList();
arguments.add("Mike");
arguments.add("asdad");
Command.send(stream, 0x01, arguments);
```

但这对客户端来说工作量很大。可以肯定的是：我们确实需要发送两个不同的命令字符，并且不希望用户必须记住它们。

相反，我们可以为要发送的每个命令添加一个不同的静态方法：

```
Command.SendAddEmployee(stream,
    "Mike", "122 Elm St", "Miami", "FL", 10000);
Command.SendLogin(stream, "Mike", "asdad");
```

但这将迫使我们所有客户端代码进行更改。目前，我们的代码中有许多地方都在构造 AddEmployeeCmd 和 LoginCommand 对象。

也许我们最好还是保持类的现状。当然，子类非常精简，但这真的有什么坏处吗？并没有。

我们完成了吗？没有，现在还有一件小事需要做，这是我们早就应该做的。我们可以将 AddEmployeeCmd 重命名为 AddEmployeeCommand。这样可以使两个子类的名称保持一致。当我们使用名称保持一致时，不太可能出错。

## 缩写

类和方法名称中的缩写是有问题的。当它们被一致使用时，可能没问题，但总的来说，我不喜欢使用它们。

我曾合作过的一个团队试图在系统中几乎每个类名里都使用 manager 和 management 这两个词。这种命名约定帮助不大，而更糟糕的是，他们以令人难以置信的多种不同方式缩写 manager 和 management。例如，有些类名为 XXXXMgr，而其他类也名为 XXXXMgr。当你准备使用一个类时，大多数时候实际上都必须去查一下，以确保名称正确。超过 50% 的时间，当我尝试猜测特定类使用了哪个后缀时，都会猜错。

