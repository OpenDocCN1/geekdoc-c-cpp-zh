
**CAUTION**

Although absolute positioning works for the hockey player sample page, it's not always a good idea for styling print-specific pages. More specifically, if you have a page that contains more than a printed page worth of content, you're better off using relative positioning and letting content flow onto multiple pages.

however, requires a bit of thought. Because you know that printed pages are a fixed size, you should use absolute positioning for all the elements on the printed page. This makes it much easier to place the content sections exactly where you want them. Finally, the last item on the list is very easy to accommodate by simply setting the display style property of the contact element to none.

Listing 25.1 shows the CSS code for the player_print.css style sheet, which incorporates these changes into a style sheet that is perfectly suited for printing hockey player pages.

## LISTING 25.1 CSS Code for the Print-Specific Hockey Player Style Sheet

```css
body {
    font-family: Verdana, Arial;
    font-size: 12pt;
    color: black;
}
div {
    padding: 9px;
}
div.title {
    font-size: 18pt;
    font-weight: bold;
    font-variant: small-caps;
    letter-spacing: 2px;
    position: absolute;
    left: 0in;
    top: 0in;
}
div.image {
    position: absolute;
    left: 0in;
    top: 0.5in;
}
div.info {
    position: absolute;
    left: 1.75in;
    top: 0.5in;
}
div.favorites {
    position: absolute;
    left: 1.75in;
    top: 2in;
}
```

## LISTING 25.1 Continued

```css
div.footer {
    position: absolute;
    text-align: left;
    left: 0em;
    top: 9in;
}
table.stats {
    width: 100%;
    text-align: right;
    font-size: 11pt;
    page-break-inside: avoid;
    left: 0in;
    top: 3.75in;
}
div.contact {
    display: none;
}
.label {
    font-weight: bold;
    font-variant: small-caps;
}
tr.heading {
    font-variant: small-caps;
    background-color: black;
    color: white;
}
tr.light {
    background-color: white;
}
tr.dark {
    background-color: #EEEEEE;
}
th.season, td.season {
    text-align: left;
}
a, a:link, a:visited {
    color: black;
    font-weight: normal;
    text-decoration: none;
}
```

Probably the neatest thing about this code is how it uses inches (in) as the unit of measure for all the absolute positioning code. This makes sense when you consider that we think of printed pages in terms of inches, not pixels. If you study the code carefully, you'll notice that the text is all black, all special style formatting has been removed from the links, and content sections are now absolutely positioned (so that they appear exactly where you want them).

## Viewing a Web Page in Print Preview

Figure 25.4 shows the print-friendly version of a hockey player page as it appears in a browser’s Print Preview window.

**FIGURE 25.4**
You can use Print Preview to view the print-friendly version of a web page before you print it.

![](img/3870a92c21cd6c467f898ec70773caaf_516_0.png)

If Figure 25.4 had shown the entire page—all 11 inches of height and then some—you would have noticed that the print-friendly version of the page now includes the footer at the very bottom of the page (see Figure 25.5).

![](img/3870a92c21cd6c467f898ec70773caaf_517_0.png)

**FIGURE 25.5**
The hockey player page was converted to a PDF document by printing it as an Adobe PDF.

Just to show you how print-friendly pages can be used in a practical situation, check out Figure 25.5. This figure shows the same hockey player page as a PDF document that can be viewed in Adobe Acrobat Reader.

> **NOTE**
> To learn more about Acrobat, visit http://www.adobe.com/products/acrobat/.

Adobe's virtual printer can be used to “print” the hockey player web page to a PDF document. You might also find PDF converters such as DoPDF (http://www.dopdf.com/) will work for you for a lower cost than the Adobe Acrobat software. Printing to a PDF effectively creates a version of the print-friendly web page in a format that can be easily shared electronically for printing.

## Summary

This chapter focused on a practical application of CSS that solves a common need: printing web pages. You began the chapter by learning what exactly constitutes a print-friendly web page. From there, you learned about the mechanism built into CSS that allows a page to distinguish between the media in which it is being rendered, and then you learned how to select a style sheet accordingly. And finally, you created a print-specific style sheet that was used to style a page just for printing. Although most users prefer viewing a page on a large computer screen to reading it on paper, there are times when a printed web page is a necessity. Be sure to give your web page visitors the utmost in flexibility by offering print-friendly pages.

## Q&A

Q. Can I use the `media` attribute of the `<link />` tag to create a style sheet specifically for viewing a web page on a handheld device?

A. Yes. By setting the `media` attribute of the `<link />` tag to handheld, you specifically target handheld devices with a style sheet. You will likely see all mobile websites eventually shift toward this approach to serve mobile pages, as opposed to using specialized markup languages such as WML (Wireless Markup Language).

Q. Do I still need to provide printer icons on my pages so that they can be printed?

A. No. The linked style sheet technique you learned about in this chapter allows you to support print-friendly web pages without any special links on the page. However, if you want to enable the user to view a print-friendly version of a page in a browser, you can link to another version of the page that uses the print-specific style sheet as its main (browser) style sheet. Or you can provide some “fine print” on the page that instructs the user to use the browser’s Print Preview feature to view the print-friendly version of the page.

## Workshop

The workshop contains quiz questions and activities to help you solidify your understanding of the material covered. Try to answer all questions before looking at the “Answers” section that follows.

## Quiz

- 1. Does having a button to a print-friendly page mean the page is actually print-friendly?

- 2. What happens to an external style sheet that is linked to a page without any `media` attribute specified?

- 3. How would you link a style sheet named `freestyle.css` to a page so that it applies only when the page is viewed on a television?

## Answers

- 1. No—you still have to link to a page with a specific style sheet applied to the content so that it appears print-friendly.

- 2. The media attribute assumes its default value of all, which causes the style sheet to target all media types.

- 3. Use the following in the `<head>` section of your HTML:

```
<link rel="stylesheet" type="text/css" href="freestyle.css" media="tv" />
```

## Exercises

- Create a print-friendly style sheet for a page that has a fair number of colors and images. Be sure to add an extra `<link />` tag to the page that links in the print-specific style sheet.

- If you're feeling really ambitious, try using the handheld value of the `<link />` tag's media attribute to create a handheld-specific version of one of your web pages. The concept is the same as creating a print-friendly page, except in this case you're dealing with an extremely constrained screen size instead of a printed page. You can test the page by publishing it and then opening it on a mobile phone or handheld browser.

This page is intentionally left blank

To this point, pretty much everything in this book has focused on getting information out to others. But you can also use your web pages to gather information from the people who read them.

Web forms enable you to receive feedback, orders, or other information from the users who visit your web pages. If you've ever used a search engine such as Google, Yahoo!, or Bing, you're familiar with HTML forms—those single field entry forms with one button that, when pressed, give you all the information you are looking for and then some. Product order forms are also an extremely popular use of forms; if you've ordered anything from Amazon.com or purchased something from an eBay seller, you've used forms. In this chapter, you learn how to create your own forms, but you learn only how to create the front-end of those forms. Working with the back-end of forms requires the knowledge of a programming language and is beyond the scope of this book. However, in some instances JavaScript can play a role in form processing, such as rudimentary form content delivery and validation.

## How HTML Forms Work

An HTML form is part of a web page that includes areas where users can enter information to be sent back to you, sent to another email address that you specify, sent to a database that you manage, or sent to another system altogether such as a third-party management system for your forms such as Salesforce.com.

Before you learn the HTML tags that are used to make your own forms, you should at least conceptually understand how the information from those forms makes its way back to you. The actual behind-the-scenes (the server-side

## WHAT YOU'LL LEARN IN THIS CHAPTER:

- How HTML forms work
- How to create the front-end of an HTML form
- How to name pieces of form data
- How to include hidden data in forms
- How to choose the correct form input controls for the situation
- How to submit form data
- Using the form object with JavaScript
- Sending form results by email
- Validating a form with JavaScript
