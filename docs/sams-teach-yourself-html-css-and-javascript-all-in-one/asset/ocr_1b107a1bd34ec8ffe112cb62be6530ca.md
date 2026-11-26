```
}
a.footerlink:link, a.footerlink:visited {
    color: #6479A0;
}
a.footerlink:hover, a.footerlink:active {
    color: #E85A5E;
}
```

As you can see in the example that follows, the class name (footerlink) appears after the selector name (a), separated by a dot, and before the pseudoclass name (hover), separated by a colon:

```
selector.class:pseudoclass
a.footerlink:hover
```

# Summary

The <a> tag is what makes hypertext “hyper.” With it, you can create links between pages and links to specific anchor points on any page. This chapter focused on creating and styling simple links to other pages using either relative or absolute addressing to identify the pages.

You learned that when you’re creating links to other people’s pages, it’s important to include the full Internet address of each page in an <a href> tag. For links between your own pages, include just the filenames and enough directory information to get from one page to another.

You discovered how to create named anchor points within a page and how to create links to a specific anchor. You also learned how to link to your email address so that users can easily send you messages. You even learned how to protect your email address from spammers. Finally, you learned methods for controlling the display of your links using CSS.

Table 7.1 summarizes the <a> tag discussed in this chapter.

| Tag/Attribute | Function |
|---|---|
| `<a>...</a>` | With the `href` attribute, this creates a link to another document or anchor; with the `id` attribute, this creates an anchor that can be linked to. |
| **Attributes** | |
| `href="address"` | The address of the document or anchor point to link to. |
| `id="name"` | The name for this anchor point in the document. |