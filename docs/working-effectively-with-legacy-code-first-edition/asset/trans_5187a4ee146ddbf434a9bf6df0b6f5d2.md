

- 7. 完成移动且代码可编译后，你可以开始移除所有已移动方法上的 MOVING 前缀。依靠编译器（315）导航到需要更改名称的位置。

这个重构的步骤相当复杂，但如果你处于一段非常复杂的代码中，如果你想在没有测试的情况下安全地提取类，这些步骤是必要的。

在没有测试的情况下提取类时，有几件事情可能会出错。我们可能注入的最隐蔽的错误是与继承相关的错误。将一个方法从一个类移动到另一个类相当混乱。你可以 Lean on the Compiler（xx）来辅助工作，但在大多数语言中，如果你尝试移动一个覆盖另一个方法的方法，一切都无从谈起。如果你这样做，原始类上该方法的调用者现在将调用基类中同名的方法。变量也可能出现类似情况。子类中的变量可以隐藏超类中同名的变量。移动它只是让被隐藏的变量可见。

要解决这些问题，我们根本不移动原始方法。我们通过提取旧方法的方法体来创建新方法。前缀只是一种机械的方式，用于生成新名称，并确保在移动前不与其他名称冲突。实例变量稍微棘手一些：我们有一个手动步骤，即在使用变量之前搜索变量的用法。这样做有可能出错。要非常小心，并与搭档一起完成。

## 提取类之后

从大类中提取类通常是一个很好的第一步。在实践中，团队这样做的最大危险是过于雄心勃勃。你可能已经做过一次 Scratch refactoring（212），或者对系统应该是什么样子有了其他看法。但请记住，你应用程序中的结构是有效的。它支持功能；它可能只是没有针对向前发展进行调整。有时你能做的最好的事情是制定一个关于重构后大类将是什么样子的看法，然后就把它忘掉。你这样做是为了发现什么是可能的。要向前发展，你必须对现有的东西保持敏感，并将其向前移动，不一定是朝着理想设计，但至少是朝着更好的方向。

## 我到处都在改同一段代码

这可能是遗留系统中最令人沮丧的事情之一。你需要做一个更改，然后想：“哦，就这样。”接着你发现你必须一遍又一遍地做同样的更改，因为你的系统中大约有十几个地方有类似的代码。你可能会觉得，如果你重新设计或重构了系统，你可能就不会有这个问题，但谁有时间做那个呢？所以你在系统中又留下了一个痛点，一种导致整体糟糕感的东西。

如果你了解重构，你就处于更有利的位置。你知道消除重复不必是一项宏大的工程，比如重新设计或重新架构。这是你在工作中可以分小块完成的事情。随着时间的推移，只要人们不在你背后引入重复，系统就会变得更好。如果他们这样做，你可以和他们采取一些措施，但不至于动手打人，不过那是另一个问题。关键问题是，值得吗？当我们热切地从一段代码中挤出重复时，我们会得到什么？结果令人惊讶。让我们看一个例子。

我们有一个基于 Java 的小型网络系统，需要向服务器发送命令。我们有两个命令，分别称为 AddEmployeeCmd 和 LogonCommand。当我们需要发出命令时，我们会实例化它并将输出流传递给它的 write 方法。

以下是两个命令类的清单。你在这里看到任何重复了吗？

```
import java.io.OutputStream;
public class AddEmployeeCmd {
String name;
String address;
String city;
String state;
String yearlySalary;
private static final byte[] header = {(byte)0xde, (byte)0xad};
private static final byte[] commandChar = {(byte)0x82};
private static final byte[] footer = {(byte)0xbe, (byte)0xef};
private static final int SIZE_LENGTH = 1;
private static final int CMD_BYTE_LENGTH = 1;

private int getSize() {
    return header.length +
        SIZE_LENGTH +
        CMD_BYTE_LENGTH +
        footer.length +
        name.getBytes().length + 1 +
        address.getBytes().length + 1 +
        city.getBytes().length + 1 +
        state.getBytes().length + 1 +
        yearlySalary.getBytes().length + 1;
}

public AddEmployeeCmd(String name, String address,
    String city, String state,
    int yearlySalary) {
    this.name = name;
    this.address = address;
    this.city = city;
    this.state = state;
    this.yearlySalary = Integer.toString(yearlySalary);
}

public void write(OutputStream outputStream)
    throws Exception {
    outputStream.write(header);
    outputStream.write(getSize());
    outputStream.write(commandChar);
    outputStream.write(name.getBytes());
    outputStream.write(0);
    outputStream.write(address.getBytes());
    outputStream.write(city.getBytes());
    outputStream.write(state.getBytes());
    outputStream.write(yearlySalary.getBytes());
    outputStream.write(0);
    outputStream.write(yearlySalary.getBytes());
    outputStream.write(0);
    outputStream.write(footer);
}
}
```

我到处都在改同一段代码

```java
import java.io.OutputStream;

public class LoginCommand {
    private String userName;
    private String passwd;
    private static final byte[] header
        = {(byte)0x8e, (byte)0xad};
    private static final byte[] footer
        = {(byte)0x8f, (byte)0x01};
    private static final byte[] commandChar
        = {(byte)0xef};
    private static final int SIZE_LENGTH = 1;
    private static final int CMD_BYTE_LENGTH = 1;

    public LoginCommand(String userName, String passwd) {
        this.userName = userName;
        this.passwd = passwd;
    }

    private int getSize() {
        return header.length + SIZE_LENGTH + CMD_BYTE_LENGTH +
               footer.length + userName.getBytes().length + 1 +
               passwd.getBytes().length + 1;
    }

    public void write(OutputStream outputStream)
        throws Exception {
        outputStream.write(header);
        outputStream.write(new byte[]{getSize()});
        outputStream.write(commandChar);
        outputStream.write(userName.getBytes());
        outputStream.write(new byte[]{0});
        outputStream.write(passwd.getBytes());
        outputStream.write(new byte[]{0});
        outputStream.write(footer);
    }
}
```

图 21.1 以 UML 显示了这些类。

| AddEmployeeCmd | LoginCommand |
| :--- | :--- |
| name : String | userName : String |
| address : String | passwd : String |
| city : String | command : char |
| state : String | commandChar : byte [] |
| yearlySalary : String | footer : byte [] |
| - header : byte [] | - SIZE : LENGTH : int |
| - commandChar : byte [] | - CMD : BYTE : LENGTH : int |
| - footer : byte [] | |
| - SIZE : byte [] | |
| - SIZE : LENGTH : int | |
| - CMD : BYTE : LENGTH : int | |
| + getSize() : int | + getSize() : int |
| + AddEmployeeCmd(...) | + LoginCommand(...) |
| + write(OutputStream) | |

图 21.1 AddEmployeeCmd 和 LoginCommand。

看起来有很多重复，但那又如何？代码量相当小。我们可以重构它，剔除重复，使其更小，但这会让我们的生活更轻松吗？也许会，也许不会；仅凭一眼很难说清楚。

让我们尝试识别重复片段并将其删除，看看最终结果。然后我们可以决定删除重复是否真的有帮助。

我们首先需要一组在每次重构后运行的测试。为了简洁，我们将从这里的描述中省略它们，但请记住它们存在。

## 第一步

当我面对重复时，我的第一反应是后退一步，了解其全部范围。当我这样做时，我开始思考最终会得到什么样的类，以及提取的重复片段会是什么样子。然后我意识到自己真的想太多了。删除小片段的重复很有帮助，并且以后更容易看到更大的重复区域。例如，在 LoginCommand 的 write 方法中，我们有这段代码：

```
outputStream.write(userName.getBytes());
outputStream.write(0x00);
outputStream.write(command.getBytes());
outputStream.write(0x00);
```

当我们写出一个字符串时，我们也会写入一个终止空字符（0x00）。我们可以这样提取重复。创建一个名为 writeField 的方法

