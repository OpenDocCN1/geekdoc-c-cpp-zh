

随后可以传递给 removeObserver() 以注销观察者。这个 EventHandle 只是一个数字，每注册一个观察者就会递增。最后，raise() 成员函数会通知所有已注册的观察者事件已被触发。

```
using EventHandle = unsigned int;

template <typename... Args>
class Event final
{
public:
    // Adds an observer. Returns an EventHandle to unregister the observer.
    [[nodiscard]] EventHandle addObserver(
        function<void(const Args&...)> observer)
    {
        auto number { ++m_counter };
        m_observers[number] = move(observer);
        return number;
    }

    // Unregisters the observer pointed to by the given handle.
    void removeObserver(EventHandle handle)
    {
        m_observers.erase(handle);
    }

    // Raise event: notifies all registered observers.
    void raise(const Args&... args)
    {
        for (const auto& [_, callback] : m_observers) { callback(args...); }
    }

private:
    unsigned int m_counter { 0 };
    map<EventHandle, function<void(const Args&...)>> m_observers;
};
```

任何希望暴露可供观察者自行注册的事件的类，只需提供 register 和 unregister 成员函数即可。得益于可变参数类模板的使用，Event 实例可以带有任意数量的参数。这使得可观察对象能够向观察者传递任何相关信息。示例如下：

```
class ObservableSubject
{
public:
    EventHandle registerDataModifiedObserver(const auto& observer) {
        return m_eventDataModified.addObserver(observer); }
    void unregisterDataModifiedObserver(EventHandle handle) {
        m_eventDataModified.removeObserver(handle); }

    EventHandle registerDataDeletedObserver(const auto& observer) {
        return m_eventDataDeleted.addObserver(observer); }
    void unregisterDataDeletedObserver(EventHandle handle) {
        m_eventDataDeleted.removeObserver(handle); }

    void modifyData()
    {
        // ...
        m_eventDataModified.raise(1, 2.3);
    }

    void deleteData()
    {
        // ...
        m_eventDataDeleted.raise();
    }

private:
    Event<int, double> m_eventDataModified;
    Event<> m_eventDataDeleted;
};
```

## 使用观察者

以下是一些测试代码，演示如何使用已实现的观察者模式。假设我们有以下可以处理修改事件的独立全局函数 `modified()`：

```
void modified(int a, double b) { printf("modified({}, {})\n", a, b); }
```

假设我们还有一个能够处理修改事件的 `Observer` 类：

```
class Observer final
{
public:
    explicit Observer(ObservableSubject& subject) : m_subject { subject }
    {
        m_subjectModifiedHandle = m_subject.registerDataModifiedObserver(
            [this](int i, double d) { onSubjectModified(i, d); });
    }

    ~Observer()
    {
        m_subject.unregisterDataModifiedObserver(m_subjectModifiedHandle);
    }

private:
    void onSubjectModified(int a, double b)
    {
        printf("Observer::onSubjectModified({}, {})\n", a, b);
    }

    ObservableSubject& m_subject;
    EventHandle m_subjectModifiedHandle;
};
```

最后，我们可以构建一个 `ObservableSubject` 实例并注册一些观察者：

```
ObservableSubject subject;

auto handleModified { subject.registerDataModifiedObserver(modified) };
auto handleDeleted { subject.registerDataDeletedObserver(
    []{ printf("deleted\n"); }) };

Observer observer { subject };
```

```
subject.modifyData();
subject.deleteData();

printIn("**");

subject.unregisterDataModifiedObserver(handleModified);
subject.modifyData();
subject.deleteData();
```

输出如下：

```
modified(1, 2.3)
Observer: onSubjectModified(1, 2.3)
deleted
Observer: onSubjectModified(1, 2.3)
deleted
```

> 注意 使用观察者模式时需要牢记的一个问题是观察者与主体之间的生命周期耦合。例如，在前面的示例中，Observer 的析构函数只有在主体仍然存活时才有效。

## 装饰器模式

装饰器模式正如其名：给类加上一个“装饰”。该模式用于在运行时增强或改变类的行为。装饰器很像派生类，但能够动态改变被装饰类的行为。权衡之处在于，与派生类相比，装饰器改变行为的方式较少；例如，装饰器无法重写某些辅助成员函数。另一方面，装饰器的主要优点是非侵入性；也就是说，它们允许你在不修改底层类代码的情况下调整行为。装饰器还可以轻松组合，以实现你所需的功能，而无需为每种组合编写派生类。

例如，如果你正在解析一个数据流，并遇到表示图像的数据，你可以临时用 ImageStream 对象装饰流对象。ImageStream 构造函数会将流对象作为参数，并内置图像解析知识。图像解析完成后，你可以继续使用原始对象来解析流的其余部分。ImageStream 充当装饰器，因为它向现有对象（流）添加了新功能（图像解析）。

## 示例：在网页中定义样式

如你可能已知，网页是使用一种名为超文本标记语言（HTML）的简单文本结构编写的。在 HTML 中，你可以使用样式标签为文本应用样式，例如 <b> 和 </b> 用于加粗，<i> 和 </i> 用于斜体。以下 HTML 行以加粗显示消息：

```
<b>A party? For me? Thanks!</b>
```

以下行以加粗和斜体显示消息：
```
<i><b>A party? For me? Thanks!</b></i>
```

HTML 中的段落用 <p> 和 </p> 标签包裹。示例如下：
```
<p>This is a paragraph.</p>
```

假设你正在编写一个 HTML 编辑应用程序。你的用户应该能够输入文本段落并为其应用一种或多种样式。你 _可以_ 将每种段落类型设为新的派生类，如图 33.7 所示，但这种设计很笨拙，并且随着新样式的添加会呈指数级增长。

![](img/1e3dba313b3eae12647163eeefc3f762_1252_0.png)

另一种选择是将带样式的段落视为段落的类型，而非 _装饰过的_ 段落。这会导致如图 33.8 所示的情况，其中 `ItalicParagraph` 作用于 `BoldParagraph`，而后者又作用于 `Paragraph`。对象的递归装饰使代码中的样式嵌套，就像它们在 HTML 中嵌套一样。

![](img/1e3dba313b3eae12647163eeefc3f762_1252_1.png)

## 装饰器的实现

首先，你需要一个 IParagraph 接口：
```
class IParagraph
{
public:
    virtual ~IParagraph() = default; // Always a virtual destructor!
    virtual std::string getHTML() const = 0;
};
```

Paragraph 类实现了这个 IParagraph 接口：
```
class Paragraph : public IParagraph
{
public:
    explicit Paragraph(std::string text) : m_text { std::move(text) } {}
    std::string getHTML() const override { return format("<p>{}</p>", m_text); }
private:
    std::string m_text;
};
```

要为段落装饰零个或多个样式，你需要一些带样式的 IParagraph 类，每个类都可以从现有的 IParagraph 构造。这样，它们就可以装饰一个段落或带样式的 IParagraph。`BoldParagraph` 类派生自 `IParagraph` 并实现 `getHTML()`。关键在于，由于你只打算将其用作装饰器，其唯一的公共非拷贝构造函数接受一个 `IParagraph` 的常量引用。

```
class BoldParagraph : public IParagraph
{
public:
    explicit BoldParagraph(const IParagraph& paragraph)
        : m_wrapped { paragraph } {}

    std::string getHTML() const override {
        return format("<b><%s></b>", m_wrapped.getHTML().c_str());
    }

private:
    const IParagraph& m_wrapped;
};
```

ItalicParagraph 类类似：

```
class ItalicParagraph : public IParagraph
{
public:
    explicit ItalicParagraph(const IParagraph& paragraph)
        : m_wrapped { paragraph } {}

    std::string getHTML() const override {
        return format("<i><%s></i>", m_wrapped.getHTML().c_str());
    }

private:
    const IParagraph& m_wrapped;
};
```

## 使用装饰器

从用户角度来看，装饰器模式很有吸引力，因为它易于应用，并且应用后是透明的。BoldParagraph 的行为与 Paragraph 完全相同。不过请记住，由于 BoldParagraph 仅包含对 IParagraph 的引用，如果你以某种方式更改了该 IParagraph 的文本，该更改也会通过 BoldParagraph 显示出来。

以下示例创建并输出一个段落，先以加粗显示，再以加粗和斜体显示：

```
Paragraph text { "A party? For me? Thanks!" };
// Bold
printIn("{}", BoldParagraph(text).getHTML());
// Bold and Italic
printIn("{}", ItalicParagraph(BoldParagraph(text)).getHTML());
```

输出如下：

```
<b><p>A party? For me? Thanks!</p></b>
<i><b><p>A party? For me? Thanks!</p></b></i>
```

## 责任链模式

当你希望多个对象都有机会执行特定操作时，会使用责任链。责任链可能最常用于事件处理。许多现代应用程序，特别是具有图形用户界面的应用程序，都设计为一系列事件和响应。例如，当用户单击“文件”菜单并选择“打开”时，会触发一个“打开”事件。当用户将鼠标移动到绘图程序的可绘制区域上方时，鼠标

