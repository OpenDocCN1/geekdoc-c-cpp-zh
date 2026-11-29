Closely related to distance selection is *scope selection*. The scope selection allows you to specify whether you'd like the matched items to be within the same or different sentences or paragraphs. The four options for making a scope selection are *same sentence*, *different sentence*, *same paragraph*, and *different paragraph*. Imagine that you want to look for occurrences of "Hobbes" and "Rawls" in the same sentence. You'd write: `$text contains text "Rawls" ftand "Hobbes" same sentence.`

The scope selection can also help you to disambiguate terms. There were, for example, two prominent intellectual figures with the name "Kohlbrugge" in Dutch history—one was a theologian and the other a naturalist. If you aim to search for the first but not the second, you might write a search that requires the presence of "Kohlbrugge" and "theology" in the same paragraph, but not "naturalist": `$text contains text ("Kohlbrugge" ftand "theologian" ftand ftnot "naturalist") same paragraph.`

The final positional filter we'll look at is *window selection*. Window selection allows you to open a window around your matches. By controlling the size of the window, you can specify how close the matched items must be to one another. In most cases, window selections function similarly to distance selections, but with a streamlined syntax. Let's rewrite our search above for "wink" and "light" using a window selection.

```
$poem contains text ("light" ftand "wink") window 6 words
```

A more natural way to write this expression, however, would be to search for instances of "light" and "wink" within a window of a sentence. Like a scope selection, you can specify your unit of comparison as *words*, *sentences*, or *paragraphs*. We could redo the expression as follows:

```
$poem contains text ("light" ftand "wink") window 1 sentences
```

This expression returns `true()`, as expected. As we see, window selections provide an easy way to search for related terms. If you need