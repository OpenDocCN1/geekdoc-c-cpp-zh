```
```html
<h3>Comparisons</h3>
<p>Here, I would talk about how my widgets compare to my competitor's widgets.</p>
</body>
</html>
```
```

> **NOTE**
> 
> By now, you've probably caught on to the fact that HTML code is often indented by its author to reveal the relationship between different parts of the HTML document, as well as for simple ease of reading. This indentation is entirely voluntary—you could just as easily run all the tags together with no spaces or line breaks, and they would still look fine when viewed in a browser. The indentations are for you so that you can quickly look at a page full of code and understand how it fits together. Indenting your code is another good web design habit and ultimately makes your pages easier to maintain, both for yourself and for anyone else who might pick up where you leave off.

As you can see in Figure 2.3, the HTML that creates headings couldn't be simpler. In this example, the phrase “My Widgets” is given the highest level of heading, and is prominently displayed, surrounding it with the <h1></h1> tag pair. For a slightly smaller (level 2) heading—for information that is of lesser importance than the title—use the <h2> and </h2> tags around your text. For content that should appear even less prominently than a level 2 heading, use the <h3> and </h3> tags around your text.

However, bear in mind that your headings should follow a content hierarchy: use only one level 1 heading, have one (or more) level 2 headings after the level 1 heading, use level 3 headings only after level 2 headings, and so on. Do not fall into the trap of assigning headings to content just to make that content display a certain way, such as by skipping headings. Instead, ensure that you are categorizing your content appropriately (as a main heading, a secondary heading, and so on) while using display styles to make that text render a particular way in a web browser.

You can also use <h4>, <h5>, and <h6> tags to make progressively less important headings. By default, web browsers seldom show a noticeable difference between these headings and the <h3> headings—although you can control that with your own CSS. Also, content usually isn’t displayed in such a manner that you’d need six levels of headings to show the content hierarchy.

It’s important to remember the difference between a title and a heading. These two words are often interchangeable in day-to-day English, but when you’re talking HTML, <title> gives the entire page an identifying name that isn’t displayed on the page itself; it’s displayed only on the browser window’s title bar. The heading tags, on the other hand, cause some text on the page to be displayed with visual emphasis. There can be only one <title> per page, and it must appear within the <head> and </head> tags; on the other hand, you can have as many <h1>, <h2>, and <h3> headings as you want, in any order that suits your fancy. However, as