the chunk options class.source and class.output. Actually, there is a wider range of similar options in **knitr**, such as class.message, class.warning, and class.error. These options can be used to add class names to the corresponding text output blocks, e.g., class.error adds classes to error messages when the chunk option error = TRUE (see Section 11.2). The most common application of these options may be styling the output blocks with CSS rules defined according to the class names, as demonstrated by the examples in Section 7.3.

Typically, a text output block is essentially a fenced code block, and its Mark-down source looks like this:

```
```
.className}
lines of output
...
```
```

When the output format is HTML, it is usually³ converted to:

```
```
<pre class="className">
<code>lines of output</code>
</pre>
```
```

The class.* options control the class attribute of the <pre> element, which is the container of the text output blocks that we mentioned above.

In fact, the class is only one of the possible attributes of the <pre> element in HTML. An HTML element may have many other attributes, such as the width, height, and style, etc. The chunk options attr.*, including attr.source, attr.output, attr.message, attr.warning, and attr.error, allow you to add arbitrary attributes to the text output blocks. For example, With attr.source = ' style="background: pink; "', you may change the background color of source blocks to pink. The corresponding fenced code block will be:

```
```
...
{style="background: pink;"}
...
...
```
```

And the HTML output will be:

```
```
<pre style="background: pink;">
...
```
```