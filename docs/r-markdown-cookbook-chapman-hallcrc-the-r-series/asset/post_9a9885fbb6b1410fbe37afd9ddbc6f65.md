
```
# embed all Rmd and csv files
xfun::embed_files(list.files(".", ".[](Rmd|csv)$"))
```

For multiple files, they are first compressed to a zip file, and the zip file will be embedded. These functions return a link, on which a reader can click on the HTML page to download the embedded file.

You can learn more technical details behind these functions from the help page ?xfun::embed_file or the blog post at https://yihui.org/en/2018/07/embed-file/. Based on the same idea, the **downloadthis** package (Mattioni Mataruna, 2020) has implemented download buttons, so that users can click buttons to download files instead of links. If you prefer using buttons, you may consider using this package.

## 7.9 Use a custom HTML template (*)

We mentioned LaTeX templates in Section 6.10. You can also specify a custom HTML template for Pandoc to convert Markdown to HTML. Below is a brief example template:

```
<html>
<head>
<title>$title$</title>
$for(css)$
<link rel="stylesheet" href="$css$" type="text/css" />
$endfor$
</head>
<body>
$body$
</body>
</html>
```

You can see that the template contains a few variables such as $title$ and $body$. You can find the full list of Pandoc variables and their meanings at https://pandoc.org/MANUAL.html#templates.

The template gives you the ultimate power to customize the HTML output.

For example, you can include arbitrary CSS stylesheets or JavaScript code or libraries in the <head> area. For example, we could use a Boolean variable draft to indicate whether the document is a draft or a final version:

```
<head>
<style type="text/css">
.logo {
    float: right;
}
</head>
<body>
<div class="logo">
$(draft)$
<!--- use draft.png to show that this is a draft -->
<img src="images/draft.png" alt="Draft mode" />
$else$
<!--- insert the formal logo if this is final -->
<img src="images/logo.png" alt="Final version" />
$endif$
</div>
$body$
</body>
```

Then we can set the variable draft to true or false in the YAML metadata of the Rmd document, e.g.,

```
---
title: "An Important Report"
draft: true
---
```

To apply a template to an Rmd document, you can save the template to a file, and pass the file path to the template option of html_document, e.g.,

```
output:
  html_output:
    template: my-template.html
```

The **rmarkdown** package uses a custom HTML template shipped with the package, which is different from Pandoc's default template. To use the latter, you can specify template: null.

## 7.10 Include the content of an existing HTML file (*)

With the includes option of the html_document format (or any other formats that support this option), you can include the content of an existing HTML file in the HTML output document in three possible places: the <head> area, the beginning of <body>, and the end of </body>.

```
output:
html_document:
  includes:
    in_header: header.html
    before_body: before.html
    after_body: after.html
```

If you are not familiar with HTML, Section 7.9 may help you better understand these options.

With the in_header option, you can inject CSS and JavaScript code into the <head> tag. With before_body, you may include a header that shows a banner or logo. With after_body, you can include a footer, e.g.,

```
<div class="footer">Copyright &copy; John Doe 2020</div>
```

Sometimes you may want to include the content of an external HTML file in an arbitrary place of the body, which can be done with htmltools::includeHTML() . You pass the path of the HTML file to this function. It will read the file, and write its content to the output document. You may also use the technique in Section 9.5, e.g.,

```
````{=html}
````{r, echo=FALSE, results='asis'}
xfun::file_string('file.html')
````
```

Please note that you must not include the content of a full HTML file in another HTML file, but can only include an HTML fragment. A full HTML file contains the <html> tag, which cannot be embedded in another <html> tag. Below is an invalid HTML document when a full HTML document is included in another HTML document:

```
<html>
<head> </head>
<body>
```

```
Parent HTML file.

<!--- htmltools::includeHTML() below -->
<html>
<head> </head>
<body>
Child HTML file.
</body>
</html>
<!--- included above -->
</body>
</html>
```

If you run into problems when including an HTML file in an HTML output document, you may check if the HTML file contains the `<html>` tag.

There is an output format `html_fragment` in the **rmarkdown** package, which generates an HTML fragment instead of a full HTML document. If you want to include the compiled results of an Rmd document in another Rmd document, the former Rmd document may use the `html_fragment` format instead of the usual `html_document`.

If you want to include an Rmd or Markdown document instead of an HTML file, you may use child documents introduced in Section 16.4.

## 7.11 Add a custom browser icon

Section 7.10 demonstrates that we can inject additional code into the HTML head, body, or footer with the `includes` option of the `html_document` format. This technique can be used to add a custom browser icon, called a favicon, to your HTML output.

Favicons are the website logos that are displayed in your browser's address bar, tab title, history, and bookmarks. For example, if you visit the CRAN website (https://cran.r-project.org) in Google Chrome, and look at the browser tab, you will see a small R logo. On mobile devices, favicons are also used in place of an App icon for websites that are pinned to the home screen.

To add a favicon to your HTML document, add the following line of code to a custom header file (such as the file `header.html` mentioned in Section 7.10):

```
<link rel="shortcut icon" href="{path to favicon file}" />
```

Recall that this file can be injected into the document <head> area using the YAML metadata:

```
output:
  html_document:
    includes:
      in_header: header.html
```

The path you provide to the href attribute in <link> should assume the same relative path structure as you would use to reference any other asset (e.g., an image or dataset). For the image itself, most small, square PNG files will work reasonably well. Bear in mind that a typical web browser will often display the image in a 16 x 16 pixel box, so simple designs are better.

If you want to ensure that each browser or platform on which your document is viewed uses a version of your icon with optimal resolution for its specific layout, you may use a service such as https://realfavicongenerator.net to generate a set of favicons and a slightly more complex version of the header HTML code. This service is currently used by the pkgdown package's pkgdown::build_favicon() function (Wickham and Hesselberth, 2020) to make a set of favicons out of R package logos.

## 7.12 Use the <details> disclosure element

As mentioned in Section 7.4, we can fold source code chunks via the option code_fold: true in the html_document format. Currently it is not possible to fold output blocks, but we can use some JavaScript tricks to make output foldable, too. This can be useful especially when the output is relatively long but not very important. We can fold it initially, and, if the reader is interested, they can unfold it to view the content. Figure 7.5 shows an example: you may click on the “Details” button to unfold the output.

# Details

# Details

```
##  [1]  1  2  3  4  5  6  7  8  9  10 11 12 13
##  [14] 14 15 16 17 18 19 20 21 22 23 24 25 26
##  [27] 27 28 29 30 31 32 33 34 35 36 37 38 39
##  [40] 40 41 42 43 44 45 46 47 48 49 50 51 52
##  [53] 53 54 55 56 57 58 59 60 61 62 63 64 65
##  [66] 66 67 68 69 70 71 72 73 74 75 76 77 78
##  [79] 79 80 81 82 83 84 85 86 87 88 89 90 91
##  [92] 92 93 94 95 96 97 98 99 100
```

FIGURE 7.5: Wrap text output in the details element.

If you are viewing the HTML version of this book, you can actually see it in action below. If you are reading the PDF or printed version, such an interaction (clicking the “Details” button) is certainly not possible.

```
##  [1]  1  2  3  4  5  6  7  8  9  10 11 12
##  [13] 13 14 15 16 17 18 19 20 21 22 23 24
##  [25] 25 26 27 28 29 30 31 32 33 34 35 36
##  [37] 37 38 39 40 41 42 43 44 45 46 47 48
```
