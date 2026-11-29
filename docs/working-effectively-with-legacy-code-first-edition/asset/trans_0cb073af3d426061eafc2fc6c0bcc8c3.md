

String accountDescription
    = detailDisplay.getAccountSymbol();
accountDescription += " : ";
...
display.setText(accountDescription);
...
}
}
...

这个老旧的 Java 类包办一切。它创建 GUI 组件，通过其 actionPerformed 处理程序接收来自它们的通知，并计算需要显示的内容并显示它。它以一种特别奇怪的方式完成所有这些工作：它构建详细文本，然后创建并显示另一个窗口。当窗口完成其工作时，它会直接从中获取信息，稍作处理，然后将其设置到自己的一个文本字段上。

我们可以尝试在测试 harness 中运行此方法，但这将是徒劳的。它会创建一个窗口，向我们显示，提示我们输入，然后继续在另一个窗口中显示一些内容。没有一个像样的地方来感知这段代码的作用。

我们能做什么？首先，我们可以开始将与 GUI 无关的工作与真正依赖于 GUI 的工作分开。因为我们正在使用 Java，可以利用可用的重构工具之一。我们的第一步是执行一组 Extract Method (415) 重构，以划分此方法中的工作。

我们应该从哪里开始？该方法本身主要是窗口框架通知的钩子。它做的第一件事是从传递给它的 action event 中获取命令的名称。如果我们提取方法的整个主体，就可以摆脱对 ActionEvent 类的任何依赖。

```
public class AccountDetailFrame extends Frame
    implements ActionListener, WindowListener
{
    private TextField display = new TextField(10);
    ...
    public AccountDetailFrame(...) { ... }
    public void actionPerformed(ActionEvent event) {
        String source = (String)event.getActionCommand();
        performCommand(source);
    }
}
public void performCommand(String source) {
    if (source.equals("project activity")) {
        detailDisplay = new DetailFrame();
        detailDisplay.setDescription(
            getDetailText() + " " + getProjectionText());
        detailDisplay.show();
        String accountDescription =
            = detailDisplay.getAccountSymbol();
        accountDescription += " :";
        ...
        display.setText(accountDescription);
        ...
    }
}
...
}
```

但这还不足以使代码可测试。下一步是为访问其他框架的代码提取方法。将 detailDisplay 字段设为类的实例变量将有所帮助。

```
public class AccountDetailFrame extends Frame
    implements ActionListener, WindowListener
{
    private TextField display = new TextField(10);
    private DetailFrame detailDisplay;
    ...
    public AccountDetailFrame(...) { ... }
    public void actionPerformed(ActionEvent event) {
        String source = (String)event.getActionCommand();
        performCommand(source);
    }
    public void performCommand(String source) {
        if (source.equals("project activity")) {
            detailDisplay = new DetailFrame();
            detailDisplay.setDescription(
                getDetailText() + " " + getProjectionText());
            detailDisplay.show();
            String accountDescription =
                = detailDisplay.getAccountSymbol();
            accountDescription += " :";
            ...
            display.setText(accountDescription);
            ...
        }
    }
    ...
}
```

## 无法检测的副作用案例

现在我们可以将使用该框架的代码提取为一组方法。我们应该给这些方法命名什么？为了获取命名灵感，我们应该从这个类的角度来看每段代码的作用，或者它为这个类计算了什么。此外，我们不应使用涉及显示组件的名称。我们可以在提取的代码中使用显示组件，但名称应隐藏这一事实。牢记这些事项，我们可以为每段代码创建命令方法或查询方法。

## 命令/查询分离

命令/查询分离是由 Bertrand Meyer 首先描述的设计原则。简单来说，就是：一个方法应该是命令或查询，但不能两者兼具。命令是可以修改对象状态但不返回值的方法。查询是返回值但不修改对象的方法。

为什么这个原则很重要？原因有很多，但最主要的是沟通。如果一个方法是查询，我们不应该需要查看其主体来发现是否可以连续多次使用它而不引起副作用。

经过一系列提取后，performCommand 方法的样子如下：

```
public class AccountDetailFrame extends Frame
    implements ActionListener, WindowListener
{
    public void performCommand(String source) {
        if (source.equals("project activity")) {
            setDescription(getDetailText() + " " + getProjectionText());
            ...
        }
        String accountDescription = getAccountSymbol();
        accountDescription += " - ";
        ...
        display.setText(accountDescription);
        ...
    }

    void setDescription(String description) {
        detailDisplay = new DetailFrame();
        detailDisplay.setDescription(description);
        detailDisplay.show();
    }

    String getAccountSymbol() {
        return detailDisplay.getAccountSymbol();
    }
    ...
}
```

现在我们已经提取了所有处理 detailDisplay 框架的代码，可以继续提取访问 AccountDetailFrame 上组件的代码。

```
public class AccountDetailFrame extends Frame
implements ActionListener, WindowListener {
    public void performCommand(String source) {
        if (source.equals("project activity")) {
            setDescription(getDetailText() + " " + getProjectionText());
            ...
        }
        String accountDescription
            = detailDisplay.getAccountSymbol();
        accountDescription = "...";
        ...
        setDisplayText(accountDescription);
        ...
    }
    void setDescription(String description) {
        detailDisplay = new DetailFrame();
        detailDisplay.setDescription(description);
        detailDisplay.show();
    }
    String getAccountSymbol() {
        return detailDisplay.getAccountSymbol();
    }
    void setDisplayText(String description) {
        display.setText(description);
    }
    ...
}
```

进行这些提取后，我们可以使用 Subclass and Override Method (401) 来测试 performCommand 方法中剩余的任何代码。例如，如果我们像这样子类化 AccountDetailFrame，我们可以验证给定 "project activity" 命令时，显示会获得正确的文本：

```
public class TestingAccountDetailFrame extends AccountDetailFrame
{
    String displayText = "";
    String accountSymbol = "";
    void setDescription(String description) {
    }
    String getAccountSymbol() {
        return accountSymbol;
    }
}
```

## 无法检测的副作用案例

```
}
void setDisplayText(String text) {
    displayText = text;
}

}
```

这里有一个测试 performCommand 方法的测试用例：

```
public void testPerformCommand() {
    TestingAccountDetailFrame frame = new TestingAccountDetailFrame();
    frame.accountSymbol = "SYM";
    frame.performCommand("project activity");
    assertEquals("SYM: basic account", frame.displayText);
}
```

当我们以这种非常保守的方式分离依赖，通过执行自动提取方法重构时，可能会得到让我们有点不舒服的代码。例如，一个创建框架并显示它的 setDescription 方法简直糟糕透顶。如果我们调用它两次会怎样？我们必须处理这个问题，但进行这些粗粒度提取是一个不错的第一步。之后，我们可以看看是否可以将框架创建移动到更好的位置。

我们现在处于什么阶段？我们最初有一个只有一个重要方法的类：performAction。我们最终得到了图 10.1 中所示的内容。

我们在 UML 图中无法真正看到这一点，但 getAccountSymbol 和 setDescription 仅使用 displayText 字段，而不使用其他内容。setDisplayText 方法仅使用名为 display 的 TextField。我们可以将这些视为独立的职责。如果我们这样做，最终可以转向类似图 10.2 中所示的内容。

| AccountDetailFrame |
|---|
| - display : TextField |
| + detailDisplay : DetailFrame |
| + performAction(ActionEvent) |
| + performCommand(String) |
| + getAccountSymbol() : String |
| + setAccountSymbol(String) |
| + setDisplayText(String) |
| + setDescription(String) |

图 10.1 AccountDetailFrame。

