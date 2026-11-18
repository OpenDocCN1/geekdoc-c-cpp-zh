+   4 Replace the original JSON text with formatted JSON text.

+   5 Adapted from code posted on the stackoverflow website by Kendall Hopkins.

+   6 Define a tab as two spaces. Adjust as necessary.

# Warning

Use this script only with `<pre>` tags that contain plain text and no markup. It will not work if other HTML tags are embedded in the text. Before using this script, back up your files or if you use version control software, commit any outstanding changes.

This script will not format malformed JSON, so you can use it to validate JSON code blocks.

# 11.5. Setting a maximum line length

For fixed-width output formats such as PDF, long lines of code in verbatim tags such as `<pre>` can present a problem; if the line length exceeds the page margins, content will be truncated. Adjusting long lines is not difficult, but when you automate the inclusion of verbatim content with, for example, XInclude, you must also automate detecting and processing long lines.

CSS offers one solution: add a media print style such as: `pre {white-space: pre-wrap; )`. This style allows text in `<pre>` tags to wrap. However, this solution does not indicate to readers that a line break has been introduced, and you have no control over where line breaks occur. The script in Example 11.7 breaks lines at a fixed location, so lines are not truncated. As with Example 11.6, you should use this script only with plain text content surrounded by `<pre>` tags. However, unlike Example 11.6, this script processes all `<pre>` tags, not just those with the class attribute set to json.

# Example 11.7 – Script to break long lines

```
<?php
/**
 * Find pre tags with long lines and break them using the &#raquo; char.
 * @param string $argv[1] The file being processed
 */
$source = $argv[1];
$wrap = 78; ①
$d = new DOMDocument();
$d->load($source);
$xp = new DOMXPath($d);
$ns = $d->documentElement->namespaceURI;
```