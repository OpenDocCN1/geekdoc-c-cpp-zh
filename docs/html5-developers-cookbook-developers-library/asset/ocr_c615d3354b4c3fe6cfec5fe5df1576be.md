content. However, at the moment, there is limited screen reader support not only for HTML5 but also for ARIA elements.

You are encouraged to use skip links at the top of a document, very often hidden with CSS, which allow people to navigate with a screen reader, keyboard, or another assistive technology to quickly “skip” or “jump” to important areas, usually the main navigation or the main content. The code would look similar to this:

```
<ul>
<li><a href="#menu">*Skip to navigation</a></li>
<li><a href="#content">*Skip to content</a></li>
</ul>
```

But with ARIA, the landmarks will be highlighted to a user so they can cycle through the options.
HTML5 validation accepts ARIA roles, and you can use the ARIA roles in HTML 4. They will cause a validation error.

These roles also provide you with a nifty CSS hook that adds to your arsenal of selectors. You may have several headers or footers on a page, but you want to style the main page header and footer differently, and you can target them in CSS like this:

```
/* to style all headers */
header {background: red; border: 5px dotted black;}

/* to style our main header, which likely has the site logo */
header[role=banner] {background: black; border: 5px solid red;}

/* to style all footers */
footer {background: blue; border: 5px dotted green;}

/* to style our site footer, which likely has copyright info */
footer[role=contentinfo] {background: green; border: 5px solid blue;}
```

You do not necessarily have to use CSS this way, but it is a nice option to have.
There is so much more to the WAI-ARIA spec and HTML5 accessibility, so we encourage you to do some further reading at the following sites:

+   - http://w3.org/TR/wai-aria
+   - http://html5accessibility.com
+   - http://pacielogroup.com/blog

# ADVANCED RECIPE:
Marking Up an Article Page with Comments

Listing 2.16 has the code needed to create an article page with comments (Figure 2.9). It uses several of the new techniques covered in this chapter.