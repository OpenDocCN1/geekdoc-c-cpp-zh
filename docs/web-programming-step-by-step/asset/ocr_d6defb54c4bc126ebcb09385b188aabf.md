The pre element is a block-level element that, unlike the others, preserves all the whitespace in its content exactly as written. A pre block should be used for any content in which spacing between characters is meaningful. By default, when rendering contents of a pre element, the browser leaves all whitespace intact, renders the text in a fixed-width font, and disables automatic word wrapping. Text in a pre element can trail off the right edge of the page, requiring a horizontal scroll bar to appear.

```
<pre>
Check out this cool <em>ASCII peace sign</em>:
   .         .
    \       /
     \     /
      \   /
       \ /
        V
</pre>
```

Check out this cool ASCII peace sign:

![](bbox=[0.08, 0.31, 0.18, 0.36])

# Example 2.32 Pre-formatted text

Example 2.32 demonstrates the pre element. Notice that the text "ASCII peace sign" is italicized. Although the content of the pre element is rendered as written, the content is still interpreted as HTML. The pre block can contain inline elements such as anchors, emphasis, and images.

# Style Suggestion

![](bbox=[0.2, 0.5, 0.28, 0.53])

If you need to show large samples of source code in your web page, the pre element generally does what you want from an appearance perspective. The text in a pre element is shown in a monospace font with the whitespace left intact. But discerning web developers who display source code use not only a pre element but also a code element inside it, as shown in Example 2.33.

```
<pre><code>
public static void main(String[] args) {
    System.out.println("Hello, world!");
}
</code></pre>
```

# Example 2.33 Using pre and code together

The code element is completely unnecessary from a visual standpoint and does nothing to alter the appearance of the source code in the pre block. However, putting the code tag there provides a more semantic meaning for the content. It is not just any preformatted text, it is source code.

One might argue, "Why should I use the code element inside the pre if it looks just fine without it?" One answer is, again, we don't choose our tags solely based on how they look in our browser. We choose them to give the proper semantic meaning to the content, and then we worry about appearance later. Another reason for the inner code element is that we can apply a style to all source code on the page, without that style affecting other pre blocks in the page that contain things other than source code.