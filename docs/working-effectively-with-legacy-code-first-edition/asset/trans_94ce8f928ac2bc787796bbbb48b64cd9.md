

## 子类化和覆盖方法

子类化和覆盖方法是面向对象程序中打破依赖的核心技术。事实上，本章中许多其他打破依赖的技术都是它的变体。

子类化和覆盖方法的核心思想是，你可以在测试上下文中使用继承来使你不关心的行为失效，或获取你关心的行为的访问权限。

让我们来看看小应用程序中的一个方法：

```
class MessageForwarder {
    private Message createForwardMessage(Session session,
        Message message)
        throws MessagingException, IOException {
        MimeMessage forward = new MimeMessage(session);
        forward.setFrom(getFromAddress(message));
        forward.setReplyTo(
            new Address[] {
                new InternetAddress(listAddress)
            });
        forward.addRecipients(Message.RecipientType.TO,
            listAddress);
        forward.addRecipients(Message.RecipientType.BCC,
            getMailListAddresses());
        forward.setSubject(
            transformSubject(message.getSubject()));
        forward.setSentDate(message.getSentDate());
        forward.addHeader(LOOP_HEADER, listAddress);
        buildForwardContent(message, forward);
        return forward;
    }
    ...
}
```

MessageForwarder 有许多这里未显示的方法。其中一个公共方法调用这个私有方法 createForwardMessage 来构建新消息。假设我们在测试时不想依赖 MimeMessage 类。它使用一个名为 session 的变量，而在测试时我们不会有真实的会话。如果我们想分离对 MimeMessage 的依赖，可以将 createForwardMessage 设为 protected，并在我们专门为测试创建的新子类中对其进行覆盖：

```
class TestingMessageForwarder extends MessageForwarder
{
    protected Message createForwardMessage(Session session,
        Message message) {
        Message forward = new FakeMessage(message);
        return forward;
    }
    ...
}
```

在这个新子类中，我们可以做任何需要做的事情来获得所需的分离或感知。在此示例中，我们基本上使 createForwardMessage 的大部分行为失效，但如果我们现在测试的特定事情不需要它，那也可以。

在生产代码中，我们实例化 MessageForwarder；在测试中，我们实例化 TestingMessageForwarder。我们能够以对生产代码进行最小修改来实现分离。我们所做的只是将方法的作用域从 private 改为 protected。

一般来说，类中的重构方式决定了你能多好地使用继承来分离依赖。有时，你想要摆脱的依赖被隔离在一个小方法中。在其他时候，你必须覆盖一个较大的方法来分离依赖。

子类化和覆盖方法是一种强大的技术，但你必须小心。在前面的示例中，我可以返回一个没有主题、发件地址等的空消息，但只有在例如测试我能将消息从软件的一个地方传到另一个地方且不关心实际内容和寻址时，这才有意义。

对我而言，编程主要是视觉化的。工作时，我脑海中会看到各种各样的图像，它们帮助我在备选方案中做出决定。遗憾的是，这些图像都不是真正的 UML，但它们仍然对我有帮助。

我经常看到的一个图像是我称之为“纸张视图”的东西。我查看一个方法，开始看到可以分组语句和表达式的所有方式。对于我能识别的方法中几乎任何小片段，我意识到如果我能将其提取到一个方法中，我就可以在测试期间用其他东西替换它。这就像我在代码上方放了一张半透明纸。新纸张可以为我想要替换的片段包含不同的代码。纸张堆栈是我测试的内容，我通过顶部纸张看到的方法是在测试时可以执行的方法。图 25.6 试图展示类的这种纸张视图。

```
public class Account
{
   public void deposit(int value) {
      balance += value;
      log.newLogMessage(date, value);
      log.flush();
   }
}

public class TestingAccount extends Account
{
   protected void logDeposit(Date date, int value) {
   }
}
```

### 图 25.6 叠加在 Account 上的 TestingAccount。

纸张视图帮助我看到了可能性，但当我开始使用子类化和覆盖方法时，我会尝试覆盖已存在的方法。毕竟，目标是让测试就位，在没有测试就位的情况下提取方法有时可能有风险。

## 步骤

要使用子类化和覆盖方法，请执行以下操作：

- 1. 识别你想要分离的依赖或你想要感知的位置。尝试找到可以覆盖以实现目标的最小方法集。
- 2. 使每个方法可覆盖。做到这一点的方法在不同编程语言中有所不同。在 C++ 中，如果方法还不是虚方法，则必须将其设为虚方法。在 Java 中，方法需要设为非 final。在许多 .NET 语言中，你也必须显式地将方法设为可覆盖。
- 3. 如果你的语言要求，请调整你将要覆盖的方法的可见性，以便它们可以在子类中被覆盖。在 Java 和 C# 中，方法至少必须具有 protected 可见性才能在子类中被覆盖。在 C++ 中，方法可以保持 private 并且仍然可以在子类中被覆盖。
- 4. 创建一个覆盖这些方法的子类。验证你能够在测试框架中构建它。

## 覆盖实例变量

构造函数中的对象创建可能会出现问题，特别是在测试中难以依赖这些对象时。在大多数情况下，我们可以使用 *提取和覆盖工厂方法*（350）来解决这个问题。但是，在不允许在构造函数中覆盖虚函数调用的语言中，我们必须考虑其他选项。其中之一是 *覆盖实例变量*。

这是一个展示 C++ 中虚函数问题的示例：

```
class Pager
{
public:
    Pager() {
        reset();
        formConnection();
    }

    virtual void formConnection() {
        assert(state == READY);
        // nasty code that talks to hardware here
        ...
    }

    void sendMessage(const std::string& address,
                     const std::string& message) {
        formConnection();
        ...
    }
    ...
};
```

在这个示例中，formConnection 方法在构造函数中被调用。将工作委托给其他函数的构造函数本身没有问题，但这段代码有点误导性。formConnection 方法被声明为虚方法，因此看起来我们可以直接使用 *子类化和覆盖方法*（401）。别太快。让我们试一下：

```
class TestingPager : public Pager
{
public:
    virtual void formConnection() {
    }
};

TEST(messaging, Pager)
{
    TestingPager pager;
    pager.sendMessage("5551212",
        "Hey, wanna go to a party? XXX000");
    LONGS_EQUAL(OKAY, pager.getStatus());
}
```

在 C++ 中覆盖虚函数时，我们就像预期的那样替换了派生类中该函数的行为，但有一个例外。当在构造函数中调用虚函数时，语言不允许覆盖。在示例中，这意味着当调用 sendMessage 时，使用 TestingPager::formConnection，这很棒。我们本不想向信息操作员发送一条调情的寻呼，但不幸的是，我们已经发送了。当我们构造 TestingPager 时，Pager::formConnection 在初始化期间被调用，因为 C++ 不允许在构造函数中覆盖。C++ 有这个规则是因为构造函数中对被覆盖虚函数的调用可能不安全。想象一下这个场景：

```
class A
{
public:
    A()
    {
        someMethod();
    }
    virtual void someMethod() {
    }
};
```

```
class B : public A
{
public:
    C *c;
    B()
    {
        c = new C;
    }
    virtual void someMethod() {
        c->doSomething();
    }
};
```

这里 B 的 someMethod 覆盖了 A 的。但请记住构造函数调用的顺序。当我们创建一个 B 时，A 的构造函数在 B 之前被调用。因此，A 的构造函数调用 someMethod()，而 someMethod 被覆盖，所以使用 B 中的那个。它尝试在类型为 C 的引用上调用 doSomething，但猜猜怎么着？它从未被初始化，因为 B 的构造函数尚未运行。

