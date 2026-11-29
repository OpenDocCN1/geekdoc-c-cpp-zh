and a function called piglatin that you want to call in several pages. You can put this partial web content into a file such as partial1.php shown in Example 5.49.

```
<blockquote><p>
I think that I shall never see <br /> A poem lovely as a tree
</p></blockquote>
```

```
<?php
function piglatin($word) {
    return substr($word, 1) . "-" . $word[0] . "ay";
}
?>
```

# Example 5.49 Partial web page, partial1.php

Suppose the second piece of reused content is a set of sayings from your father, who always repeats the same sayings over and over, so you want to reflect this repetition in your pages. The sayings might be represented as a list, such as the content of partial2.php shown in Example 5.50.

```
<ul>
<li>It's better to be lucky than smart.</li>
<li>No good deed goes unpunished.</li>
</ul>
```

# Example 5.50 Partial web page, partial12.php

Now let's consider a page that wants to include the partial content from the prior examples. We can use include to essentially paste those files' contents into the overall page at whatever place we desire. Example 5.51 shows the overall page's code. Notice that the HTML text from each partial page injects into the overall point at the exact place where the include code appears, so the poem comes before the "My dad always says" paragraph, while the bulleted list comes after, and so on. Also notice that once we've included partial2.php in the overall page, we can call the piglatin function that was defined in partial2.php in the overall page's code. We use the function to create the text "arty-may" in the page.