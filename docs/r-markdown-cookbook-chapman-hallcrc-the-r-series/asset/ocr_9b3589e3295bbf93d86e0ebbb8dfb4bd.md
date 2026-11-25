The CSS attribute `display: inline-block` means the output code blocks (i.e., the `<pre>` tags in HTML) should be displayed as inline elements. By default, these blocks are displayed as block-level elements (i.e., `display: block;`) and will occupy whole rows. The chunk option `collapse = TRUE` means the text output will be merged into the R source code block, so both the source and its text output will be placed in the same `<pre>` block.

If you want to arrange arbitrary content side by side in HTML output, you can use Pandoc's Div.⁴ The name "Div" comes from the HTML tag `<div>`, but you can interpret it as an arbitrary block or container. A Div starts and ends with three or more colons (e.g., `:::`). A Div with more colons can contain Divs with fewer colons. An important and useful feature of the fenced Div is that you can attach attributes to it. For example, you can apply the CSS attribute `display: flex;` to an outside container, so that the inside containers will be placed side by side:

```
---
output: html_document
---

::: {style="display: flex;"}
::: {}
Here is the **first** Div.

:::{.r}
str(iris)
:::{.r}

:::

::: {}
And this block will be put on the right:

:::{.r}
plot(iris[, -5])
:::

:::

:::
```

In the above example, the outside Div (:::) contains two Divs (::: ). You can certainly add more Divs inside. To learn more about the very powerful CSS attribute `display: flex;` (CSS Flexbox), you may read the guide at https://css-tricks.com/snippets/css/a-