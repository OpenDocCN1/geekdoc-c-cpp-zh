The alternative is to consider styled paragraphs not as types of paragraphs, but as decorated paragraphs. This leads to situations like the one shown in Figure 29-7, where an ItalicParagraph operates on a BoldParagraph, which in turn operates on a Paragraph. The recursive decoration of objects nests the styles in code just as they are nested in HTML.

![](bbox=[0.7, 0.1, 0.93, 0.29])

# Implementation of a Decorator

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
}
```