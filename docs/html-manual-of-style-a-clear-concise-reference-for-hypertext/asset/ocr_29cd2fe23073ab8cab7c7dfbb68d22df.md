+   > author The current document's author's home or profile page.
+   > canonical The official or authoritative URL for the current document.
+   > first Indicates that the current document is part of a series. The href points to the first page in the series.
+   > help A link to help documentation.
+   > index A link to a table of contents or index listing that includes the current document.
+   > last Indicates that the current document is part of a series. The href points to the last page in the series.
+   > license A reference page documenting the licensing terms of a copyright covering the current document.
+   > next The URL of the document that follows the current document in a series.
+   > pingback The address of the pingback server for the current document.
+   > prev The URL of the document that precedes the current document in a series.
+   > search A link to a page for searching through the current document's content and its related pages.
+   > tag The URL is a reference page for a tag that applies to the current document.
+   > up A link to the parent of the current document in a tree-structured collection of pages.

Link elements are not required. They are provided primarily to make the Web more knowledgeable about the resources it hosts and as an aid to organizations that deploy custom robots. Here are some additional examples:

```
<link rel="stylesheet" href="/css/style.css" type="text/css"/>
<link rel="alternate" type="application/rss+xml" title="example.com RSS Feed" href="http://example.com/feed/"/>
<link rel="pingback" href="http://example.com/xmlrpc.php"/>
<link rel="icon" href="/favicon.ico"/>
<link rel="index" title="example.com" href="http://example.com/"/>
<link rel="canonical" href="http://example.com/"/>
```