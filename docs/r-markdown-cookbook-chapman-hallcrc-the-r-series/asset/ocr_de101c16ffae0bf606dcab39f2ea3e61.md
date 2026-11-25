```
</pre>
```

You can find more examples in Section 5.7 and Section 12.3.

As a technical note, the chunk options class.* are just special cases of attr. *, e.g., class.source = ' numberLines ' is equivalent to attr.source ='.numberLines' (note the leading dot here), but attr.source can take arbitrary attribute values, e.g., attr.source = c ( ' .number Lines ', 'start-From="11"').

3 It could also be converted to <div class="className"></di v>. You may view the source of the HTML output document to make sure.

These options are mostly useful to HTML output. There are cases in which the attributes may be useful to other output formats, but these cases are relatively rare. The attributes need to be supported by either Pandoc (such as the .number Lines attribute, which works for both HTML and LaTeX output), or a third-party package (usually via a Lua filter, as introduced in Section 4.20).

# 11.14 Post-process plots(*)

After a plot is generated from a code chunk, you can post-process the plot file via the chunk option fig.process, which should be a function that takes the file path as the input argument and returns a path to the processed plot file. This function can have an optional second argument options, which is a list of the current chunk options.

Below we show an example of adding an R logo to a plot using the extremely powerful magick package (Ooms, 2020). If you are not familiar with this package, we recommend that you read its online documentation or package vignette, which contains lots of examples. First, we define a function add_logoof():

```
add_logo <- function(path, options) {
  # the plot created from the code chunk
  img <- magick::image_read(path)
  # the R logo
  logo <- file.path(R.home("doc"), "html", "logo.jpg")
  logo <- magick::image_read(logo)
  # the default gravity is northwest, and users can change
  # it via the chunk option magick.gravity
  if (is.null(g <- options$magick.gravity))
    g <- "northwest"
  # add the logo to the plot
  img <- magick::image_composite(img, logo, gravity = g)
```