# 15.2.2 Defending Against XSS

| Function | Description |
|---|---|
| htmlspecialchars(s) | Replaces certain characters with HTML character entities |
| htmlspecialchars_decode(s) | Converts all HTML entities from encoded forms back into plain text; opposite of htmlspecialchars |
| htmlentities(s) | Replaces _all_ characters that have an equivalent HTML character entity with that entity |
| html_entity_decode(s) | Converts all HTML entities back to regular characters; the opposite of htmlentities |

Table 15.1 PHP functions for encoding and decoding HTML entities

The proper way to deal with most types of code injection, including cross-site scripting, goes back to our discussion of the security mindset. We must not trust the input sent to us by the user. In particular, we must never directly insert that input into our own pages without first processing it to make sure that it is free of HTML, or JavaScript or other malicious code.

> Security Note
> Never insert user input directly into a HTML page. (It must be encoded first.)

The real problem in this case is that the user's input can contain characters like < or & that have meaning in HTML's syntax. We could write code of our own to look for such characters and encode them into safer character entity equivalents. But that isn't necessary, because the authors of PHP have already taken care of this for us. There are several provided functions in PHP that accept a string as a parameter and return a safely HTML-encoded version of that string. The most commonly used function is htmlspecialchars(). When you call this function and pass it a string, it returns a new string with each potentially harmful character replaced by an equivalent HTML character entity reference. For example, < is replaced by &lt; in the encoded string. This process of replacing HTML content with character entities is also called HTML-encoding a string. Example 15.6 shows a sample call.

```
$text = "<p> hi 2 u & me </p>";
$text = htmlspecialchars($text); # "&lt;p&gt; hi 2 u &amp; me &lt;/p&gt;"
```

Example 15.6 Using htmlspecialchars to encode text

Another function htmlentities is like htmlspecialchars but more aggressive. The htmlentities function replaces every character that has an equivalent entry with that entity, even if the character was not potentially harmful. For example, htmlentities replaces all apostrophe ' characters with &#039;. But we don't need this extra level of encoding to protect against XSS attacks, and it leads to larger and less readable strings, so we recommend using htmlspecialchars instead.

Example 15.7 shows our Magic 8-ball answer page modified to use htmlspecialchars. The sample output shown demonstrates that now if the attacker tries to insert HTML, or JavaScript content into the page, the tags are simply echoed (because they are encoded now with entities like &lt;) rather than actually being inserted as HTML or JavaScript code in the page. The page is now secure against cross-site scripting attacks.