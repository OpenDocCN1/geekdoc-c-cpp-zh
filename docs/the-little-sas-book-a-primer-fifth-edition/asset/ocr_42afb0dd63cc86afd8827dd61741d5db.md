# ## 5.8 Customizing Titles and Footnotes

In ODS output, your style template tells SAS how titles and footnotes should look. However, you can easily change the appearance of titles and footnotes by inserting a few simple options in your TITLE and FOOTNOTE statements.

The general form for a TITLE or FOOTNOTE statement is

```
TITLE  options 'text-string-1'  options 'text-string-2' ... options 'text-string-n';
FOOTNOTE options 'text-string-1'  options 'text-string-2' ...options 'text-string-n';
```

Text can be broken into pieces with different options for each piece. SAS will concatenate text strings just the way you type them, so be sure to include any necessary blanks. Each option applies to the text string that follows, and stays in effect until another value is specified for that option, or until the end of the statement. Here are the main options that you can choose:

+   * COLOR=      specifies a color for the text.
+   * BCOLOR=     specifies a color for the background of the text.
+   * HEIGHT=      specifies the height of the text.
+   * JUSTIFY=     requests justification.
+   * FONT=        specifies a font for the text.
+   * BOLD         makes text bold.
+   * ITALIC       makes text italic.

**Color** The COLOR= option specifies the color of the text. This statement

```
TITLE COLOR=BLACK 'Black ' COLOR=GRAY 'Gray ' COLOR=LTGRAY 'Light Gray';
```

would produce this title:

Black Gray Light Gray

SAS supports hundreds of colors ranging from primary colors—red—to more esoteric colors—LIGRP (light grayish purplish red). These colors can be specified by name—BLUE—or by hexadecimal code—#0000FF. In fact, SAS recognizes more than a half-dozen naming schemes for specifying color.2 Names of colors need quotation marks if the name is longer than 8 characters or contains embedded spaces. RGB hexadecimal codes beginning with a pound sign also require quotation marks. If you want to specify color by name, here is a list of basic colors you can start with: AQUA, BLACK, BLUE, FUCHSIA, GREEN, GRAY, LIME, MAROON, NAVY, OLIVE, PURPLE, RED, SILVER, TEAL, WHITE, YELLOW.

**Background color** The BCOLOR= option specifies a background color. This statement uses an RGB hexadecimal code:

```
TITLE BCOLOR=#C0C0C0 'This Title Has a Gray Background';
```

and produces this title:

This Title Has a Gray Background