```
~~~{=html}
<p>Any <strong>raw</strong> HTML content works here.
For example, here is a Youtube video:

<iframe width="100%" height="400"
src="https://www.youtube.com/embed/s3JldKoA0zw?rel=0"
frameborder="0" allow="autoplay; encrypted-media"
allowfullscreen></iframe>
~~~
```

The attribute name is the Pandoc output format name. If you want to know the output format name, you may check the output of the code chunk below inside an Rmd document:

```
~~~{r}
knitr::::pandoc_to()
~~~
```

Please note that raw content is only visible to a specific output format. For example, raw LaTeX content will be ignored when the output format is HTML.

# 9.6 Custom blocks (*)

Section 2.7.3 of the bookdown book mentioned howwe can use custom blocks in R Markdown to customize the appearance of blocks of content. This can be a useful way to make some content stand out from your report or book, to make sure that your readers take away the key points from your work. Examples of how these blocks could be used include:

+   - display a warning message to make sure users are using up-to-date packages before running your analysis;
+   - add a link at the beginning of your document to your GitHub repository containing the source;
+   - highlight key results and findings from your analysis.

3https://bookdown.org/yihui/bookdown/custom-blocks.html

In this section, we will explain how to create your own custom blocks for both PDF and HTML output. They can both use the same formatting syntax in the R Markdown document, but require different configurations.