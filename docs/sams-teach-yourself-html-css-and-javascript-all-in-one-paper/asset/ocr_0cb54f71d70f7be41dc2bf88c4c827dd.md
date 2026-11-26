**CAUTION**

Although absolute positioning works for the hockey player sample page, it's not always a good idea for styling print-specific pages. More specifically, if you have a page that contains more than a printed page worth of content, you're better off using relative positioning and letting content flow onto multiple pages.

however, requires a bit of thought. Because you know that printed pages are a fixed size, you should use absolute positioning for all the elements on the printed page. This makes it much easier to place the content sections exactly where you want them. Finally, the last item on the list is very easy to accommodate by simply setting the display style property of the contact element to none.

Listing 25.1 shows the CSS code for the player_print.css style sheet, which incorporates these changes into a style sheet that is perfectly suited for printing hockey player pages.

# LISTING 25.1 CSS Code for the Print-Specific Hockey Player Style Sheet

```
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