The following line displays the message in bold and italic:
<i><b>A party? For me? Thanks!</b></i>

Paragraphs in HTML are wrapped in <p> and </p> tags. Here's an example:
<p>This is a paragraph.</p>

Suppose you are writing an HTML editing application. Your users should be able to type in paragraphs of text and apply one or more styles to them. You _could_ make each type of paragraph a new derived class, as shown in Figure 33.7, but that design is cumbersome and would grow exponentially as new styles are added.

![](bbox=[0.53, 0.2, 0.93, 0.305])

The alternative is to consider styled paragraphs not as types of paragraphs, but as _decorated_ paragraphs. This leads to situations like the one shown in Figure 33.8, where an `ItalicParagraph` operates on a `BoldParagraph`, which in turn operates on a `Paragraph`. The recursive decoration of objects nests the styles in code just as they are nested in HTML.

![](bbox=[0.66, 0.32, 0.93, 0.545])

# Implementation of a Decorator

To start, you need an IParagraph interface:
class IParagraph
{
public:
    virtual ~IParagraph() = default; // Always a virtual destructor!
    virtual std::string getHTML() const = 0;
};

The Paragraph class implements this IParagraph interface:
class Paragraph : public IParagraph
{
public:
    explicit Paragraph(std::string text) : m_text { std::move(text) } {}
    std::string getHTML() const override { return format("<p>{}</p>", m_text); }
private:
    std::string m_text;
};

To decorate a Paragraph with zero or more styles, you need styled IParagraph classes, each one constructible from an existing IParagraph. This way, they can all decorate a Paragraph or a styled IParagraph. The `BoldParagraph` class derives from `IParagraph` and implements `getHTML()`. The key here is that since you only intend to use it as a decorator, its single public non-copy constructor takes a reference-to-const to an `IParagraph`.