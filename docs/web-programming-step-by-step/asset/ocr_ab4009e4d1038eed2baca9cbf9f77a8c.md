Additionally there are several HTML characters that you must use character entities for in order for them to appear correctly on the webpage and not be interpreted by the browser. These include:

+   * blank spaces (groups of spaces are collapsed in HTML)
+   * less-than signs (begins an HTML tag)
+   * greater than signs (ends an HTML tag)
+   * ampersands (begins a character entity)

There are two ways to designate a character entity references: using an entity name or an entity number. Entity names use the following syntax:

```
&EntityName;
```

Entity numbers use the following syntax:

```
&#UnicodeNumber;
```

Entity references are case-sensitive. Table 2.6 lists some of the most commonly used ones. On the Internet there are many complete lists of character entity references. The References section of this chapter links to one of them.

Example 2.29 shows an HTML fragment that uses several character entities to encode a segment of HTML code to be displayed in the page.

| Character | Description | Entity Name/# |
| :--- | :--- | :--- |
| & | Ampersand | &amp; |
| < | Less-than | &lt; |
| > | Greater than | &gt; |
| " | Quotation mark | &quot; |
| © | Copyright mark | &copy; |
| ° | Degree | &deg; |
| | Non-breaking space | &nbsp; |
| ♥ | Heart | &hearts; |
| ¿ | Interrobang | &#8253; |

# Table 2.6 Common character entity references

```
<p>
To search for a popular name, use this HTML code: <br />
&lt;a href=&quot;http://www.google.com/search?q=jessica &quot; &amp;ie=utf-8&quot;&gt;Search for Jessica&lt;/a&gt;
</p>
```

To search for a popular name, use this HTML code:

```
<a href="http://google.com/search?q=jessica&ie=utf-8">Search for Jessica</a>
```

# Example 2.29 Character entity references