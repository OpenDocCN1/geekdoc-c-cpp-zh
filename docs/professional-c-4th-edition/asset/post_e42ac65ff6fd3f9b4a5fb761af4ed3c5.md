
## Using an Adaptor

Because adaptors exist to provide a more appropriate interface for the underlying functionality, their use should be straightforward and specific to the particular case. Given the previous implementation, the following code snippet uses the new simplified interface for the Logger class:

```
NewLoggerAdaptor logger;
logger.log("Testing the logger.");
```

It produces the following output:

```
Logger constructor
NewLoggerAdaptor constructor
INFO: Testing the logger.
```

## THE DECORATOR PATTERN

The decorator pattern is exactly what it sounds like: a “decoration” on an object. It is also often called a wrapper. The pattern is used to add or change the behavior of an object at run time. Decorators are a lot like derived classes, but their effects can be temporary. For example, if you have a stream of data that you are parsing and you reach data that represents an image, you could temporarily decorate the stream object with an ImageStream object. The ImageStream constructor would take the stream object as a parameter and would have built-in knowledge of image parsing. Once the image is parsed, you could continue using the original object to parse the remainder of the stream. The ImageStream acts as a decorator because it adds new functionality (image parsing) to an existing object (a stream).

## Example: Defining Styles in Web Pages

As you may already know, web pages are written in a simple text-based structure called HyperText Markup Language (HTML). In HTML, you can apply styles to a text by using style tags, such as <B> and </B> for bold and <I> and </I> for italic. The following line of HTML displays the message in bold:

```
<B>A party? For me? Thanks!</B>
```

The following line displays the message in bold and italic:

```
<I><B>A party? For me? Thanks!</B></I>
```

Suppose you are writing an HTML editing application. Your users will be able to type in paragraphs of text and apply one or more styles to them. You could make each type of paragraph a new derived class, as shown in Figure 29-6, but that design could be cumbersome and would grow exponentially as new styles were added.

![](img/824a9160aaa61f71870f6e44ff1591b0_1032_0.png)

FIGURE 29-6

The alternative is to consider styled paragraphs not as types of paragraphs, but as decorated paragraphs. This leads to situations like the one shown in Figure 29-7, where an ItalicParagraph operates on a BoldParagraph, which in turn operates on a Paragraph. The recursive decoration of objects nests the styles in code just as they are nested in HTML.

![](img/824a9160aaa61f71870f6e44ff1591b0_1033_0.png)

## Implementation of a Decorator

To start, you need an IParagraph interface:

```
class IParagraph
{
public:
    virtual ~IParagraph() = default; // Always a virtual destructor!
    virtual std::string getHTML() const = 0;
};
```

The Paragraph class implements this IParagraph interface:

```
class Paragraph : public IParagraph
{
public:
    Paragraph(std::string_view text) : mText(text) {}
    virtual std::string getHTML() const override { return mText; }
private:
    std::string mText;
};
```

To decorate a Paragraph with zero or more styles, you need styled IParagraph classes, each one constructible from an existing IParagraph. This way, they can all decorate a Paragraph or a styled IParagraph. The BoldParagraph class derives from IParagraph and implements getHTML(). However, because you only intend to use it as a decorator, its single public non-copy constructor takes a const reference to an IParagraph.

```
class BoldParagraph : public IParagraph
{
public:
    BoldParagraph(const IParagraph& paragraph) : mWrapped(paragraph) {}
    virtual std::string getHTML() const override
    {
        return "<B>" + mWrapped.getHTML() + "</B>";
    }
private:
    const IParagraph& mWrapped;
};
```

The ItalicParagraph class is almost identical:

```
class ItalicParagraph : public IParagraph
{
public:
    ItalicParagraph(const IParagraph& paragraph) : mWrapped(paragraph) {}
    virtual std::string getHTML() const override {
        return "<I>" + mWrapped.getHTML() + "</I>";
    }
private:
    const IParagraph& mWrapped;
};
```

## Using a Decorator

From the user's point of view, the decorator pattern is appealing because it is very easy to apply, and is transparent once applied. The user doesn't need to know that a decorator has been employed at all. A BoldParagraph behaves just like a Paragraph.

Here is a quick example that creates and outputs a paragraph, first in bold, then in bold and italic:

```
Paragraph p("A party? For me? Thanks!");
// Bold
std::cout << BoldParagraph(p).getHTML() << std::endl;
// Bold and Italic
std::cout << ItalicParagraph(BoldParagraph(p)).getHTML() << std::endl;
```

The output is as follows:

```
<B>A party? For me? Thanks!</B>
<I><B>A party? For me? Thanks!</B></I>
```

## THE CHAIN OF RESPONSIBILITY PATTERN

A chain of responsibility is used when you want a number of objects to get a crack at performing a particular action. The technique can employ polymorphism so that the most specific class gets called first and can either handle the call or pass it up to its parent. The parent then makes the same decision—it can handle the call or pass it up to its parent. A chain of responsibility does not necessarily have to follow a class hierarchy, but it typically does.

Chains of responsibility are perhaps most commonly used for event handling. Many modern applications, particularly those with graphical user interfaces, are designed as a series of events and responses. For example, when a user clicks the File menu and selects Open, an open event has occurred. When the user moves the mouse over the drawable area of a paint program, mouse move events are generated continuously. If the user presses down a button on the mouse, a mouse down event for that button-press is generated. The program can then start paying attention to the mouse move events, allowing the user to “draw” some object, and continue doing this until the mouse up event occurs. Each operating system has its own way of naming and using these events, but the overall idea is the same: when an event occurs, it is somehow communicated to the program, which takes appropriate action.

As you know, C++ does not have any built-in facilities for graphical programming. It also has no notion of events, event transmission, or event handling. A chain of responsibility is a reasonable approach to event handling to give different objects a chance to handle certain events.

## Example: Event Handling

Consider a drawing program, which has a hierarchy of Shape classes, as in Figure 29-8.

![](img/824a9160aaa61f71870f6e44ff1591b0_1035_0.png)

The leaf nodes can handle certain events. For example, Circle can receive mouse move events to change the radius of the circle. The parent class handles events that have the same effect, regardless of the particular shape. For example, a delete event is handled the same way, regardless of the type of shape being deleted. With a chain of responsibility, the leaf nodes get the first crack at handling a particular event. If that leaf node cannot handle the event, it explicitly forwards the event to the next handler in the chain, and so on. For example, if a mouse down event occurs on a Square object, first the Square gets a chance to handle the event. If it doesn't handle the event, it forwards the event to the next handler in the chain, which is the Shape class for this example. Now the Shape class gets a crack at handling the event. If Shape can't handle the event either, it could forward it to its parent if it had one, and so on. This continues all the way up the chain. It's a chain of responsibility because each handler may either handle the event, or pass the event up to the next handler in the chain.

## Implementation of a Chain of Responsibility

The code for a chained messaging approach varies based on how your operating system handles events, but it tends to resemble the following code, which uses integers to represent types of events:

```
void Square::handleMessage(int message)
{
    switch (message) {
    case kMessageMouseDown:
        handleMouseDown();
        break;
    case kMessageInvert:
        handleInvert();
    default:
        // Message not recognized--chain to base class.
        Shape::handleMessage(message);
    }
}
