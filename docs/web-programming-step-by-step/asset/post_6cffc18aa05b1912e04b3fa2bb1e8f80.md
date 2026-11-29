
site that checks your HTML code to be sure it meets the official W3C specifications. A validator is a great thing to run the documents and styles you create because it will allow you to quickly find and fix problems in your web pages. Common mistakes the validators can detect and give you hints on how to fix include malformed elements, unclosed tags, incorrectly nested elements, and deprecated elements and properties, among other things.

The validator allows you to submit your code for validation in three ways:

- Provide the validator a URL of an HTML file on the Internet,
- Upload an HTML file from your hard drive, or
- Copy and paste the HTML code to be validated.

![](img/b9238616310716971170a44e5b96fc70_62_0.png)

Figure 2.4 W3C HTML validator output

The validator's output looks like that shown in Figure 2.4. One thing to note about the output is that a single mistake in your code often cascades into a listing of many errors in the validator. You should always take a look at the first error first, fix it, and then re-run the validator. For example, when we initially ran the validator on our own HTML version of this chapter, it listed 297 errors! However, all of them were caused by around a dozen total mistakes, most of them minor errors such as missing </p> or </li> tags.

If your pages are posted on the Internet, another way to send your code to the validator is to add a link on any page you create that, when clicked, will run the W3C validator on that page. This link should target the URL http://validator.w3.org/check/referer. Such a link is shown in Example 2.38.

```html
<p>
<a href="http://validator.w3.org/check/referer">Validate this page</a>
</p>
```

Example 2.38 W3C HTML validator link

We place such a link on many of our pages related to this textbook, to show our support for standards-compliant web sites. (Hopefully our pages don't contain any errors!)

The validator is pickier than browsers, which may render bad HTML correctly. But by adhering to standards, you are assured your page will render correctly across any compliant browser. Therefore we recommend you run the validator on any page used in a professional or classroom setting.

### 2.3.3 Web Page Metadata

| Element | meta |
| :--- | :--- |
| Description | Metadata about your page (placed in head section) |
| Syntax | `<meta charset="value" />`<br>`<meta name="name" content="value" />`<br>`<meta http-equiv="name" content="value" />` |

Metadata is data about data. In the case of web pages, sometimes it's useful to put some information inside your page that describes the page itself. For example, you may want to describe the page so that search engines can more easily learn how to catalog your page when they index it. Or you may be providing additional information about the page to web editing software like Dreamweaver or FrontPage. Or you might want to inform the user's browser that the page has moved to a new location. All of these things are done by placing meta tags in the head section of a page.

`<meta name="description" content="UM CSE 154 course web site." />`<br>`<meta name="keywords" content="web programming, HTML, CSS, PHP" />`

A meta tag can carry one of a variety of different pieces of information based on its name or http-equiv attributes. Another common usage of the meta tag is to use the charset attribute to indicate the character encoding used to write the page, which helps pages work better for international users. On all of our pages we will set the charset to "utf-8", a variant of the flexible Unicode standard encoding. Here are the most common values of the attributes and their meanings:

| Name | Value | Description |
| :--- | :--- | :--- |
| charset | utf-8, ... | international character set used by the page |
| name | author | names of author(s) of the page |
| | description | describes the page's content; used as Google "snippet" |
| | keywords | suggestion to search engines about keywords for this site |
| | generator | what software was used to create this page |
| | revised | date when the page was last updated |
| http-equiv | content-type | MIME type of data held in this page |
| | expires | date when the page's content will become out of date |
| | refresh | time and/or URL to which the browser should redirect |

You don't strictly need any meta tags in your page for it to be valid HTML, and meta tags have no appearance in the browser. But they are very useful when writing a professional and W3C-valid page. The meta content-type tag is used by the W3C validator to understand the character encoding of your page. Without this tag, you may get a "tentatively valid" warning from the validator.

Search engines like Google also use the content of your meta description tag as their short "snippet" of text to display in their search results, along with the page's title as the main search link text. Being able to impact how search engines display your page is very powerful if you want more hits! One of the authors of this textbook has previously published a Java book, and Example 2.39 shows the actual page header for his Java book's web site. Figure 2.5 shows how the meta tags have made it into the actual Google search results.

```html
<!DOCTYPE html>
<html>
<head>
<title>Building Java Programs: A Back to Basics Approach,
by Stuart Reges and Marty Stepp</title>
<meta charset="utf-8" />
<meta name="description" content="Authors' web site for Building Java
Programs, a textbook designed for use in a first course in computer science." />
<meta name="keywords" content="web programming, HTML, CSS, PHP" />
</head>
<body>
...
</body>
</html>
```

Example 2.39 Web page with meta tags

![](img/b9238616310716971170a44e5b96fc70_64_0.png)

Figure 2.5 Google search result using metadata as "snippet"

Another handy use of meta tags is for redirecting the browser when a page moves. To do this,
use a meta tag with a name of refresh and content of the number of seconds to delay before refreshing, followed by a semicolon, followed by url= and the new URL to which the browser should redirect. You can use a delay of 0 seconds for an immediate redirect. For example, if your page has moved to the URL of http://www.example.com/foo.html, you'd use the following tag:

```html
<meta http-equiv="refresh" content="5;url=http://www.example.com/foo.html" />
```

## Self-Check

- 9. What are web standards? Why should you follow them?
- 10. Does the front page of Google use compliant HTML? If not, how many errors does it have?
- 11. Pick three web sites and use the HTML validator to see if they comply to W3C standards.
- 12. What are three uses of meta tag? Which meta tag is used for a search engine "snippet"?
- 13. Many HTML editing programs such as Dreamweaver or Microsoft FrontPage insert meta generator tags in documents you create with them, like this:
  `<meta name="generator" content="Microsoft FrontPage 6.0" />`

  Why do you suppose they do this, even though the meta tag cannot be seen on the page?

## Chapter Summary

- Hypertext Markup Language (HTML) is the language that describes web page content. HTML5 is a newer version of HTML with more features for the modern web.
- HTML consists of elements. An element consists of text, tags describing the text, and attributes. Some common HTML elements are for paragraphs, headings, links, images, and lists.
- Elements are classified as block or inline. Block elements appear differently in the browser; each is given its own horizontal and vertical space on the page.
- HTML elements should be chosen based on content rather than appearance in the browser.
- The W3C HTML validator checks the syntax of your code.

## References

- List of all HTML tags: http://www.w3schools.com/tags/default.asp
- Which elements can nest inside others: http://www.cs.tut.fi/~jkorpela/html/nesting.html
- List of HTML character entities: http://www.w3schools.com/tags/ref_entities.asp
- W3C HTML 5 Specification: http://www.w3.org/TR/html5/
- W3C HTML 5 Elements Reference: http://www.w3.org/wiki/HTML5/Elements
- Differences between HTML5/HTML: http://www.w3.org/TR/html5-diff/
- HTML 4.01 specification: http://www.w3.org/TR/html401
- Original HTML proposal: http://www.w3.org/MarkUp/draft-ietf-iiir-html-01.txt
- W3C HTML validator: http://validator.w3.org/
- Wikipedia - HTML5: http://en.wikipedia.org/wiki/HTML5
- State of HTML5 audio: www.phoboslab.org/log/2011/03/the-state-of-html5-audio
- State of HTML5 video: http://www.longtailvideo.com/html5/
- Wikipedia - Web standards: http://en.wikipedia.org/wiki/Web_standards
