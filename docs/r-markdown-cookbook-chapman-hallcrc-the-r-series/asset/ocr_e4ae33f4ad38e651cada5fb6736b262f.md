```
# How it works

Write a code chunk to a file ‘preamble.tex’ to define the header and
footer of the PDF output document:

```{cat, engine.opts=list(file = 'preamble.tex')}
\usepackage{fancyhdr}
\usepackage{lipsum}
\pagestyle{fancy}
\fancyhead[CO,CE]{This is fancy header}
\fancyfoot[CO,CE]{And this is a fancy footer}
\fancyfoot[LE,RO]{The page
\fancypagestyle{plainli}\pagestyle{fancy}
```

\lipsum[1-15]

# More random content

\lipsum[16-30]
```

In the LaTeX code in the cat code chunk above, we have defined the header and footer of the PDF document. If we also want to show the author name in the footer, we can append the author information to preamble.tex in another cat code chunk with options engine.opts = list(file = 'preamble.tex', append = TRUE) and code = sprintf('\\fancyfoot[LO,RE]{%s6s}', rmarkdown::metadata$author). To understand how this works, recall that we mentioned earlier in this section that engine.opts is passed to base::cat() (so append = TRUE is passed earlier to cat())), and you may understand the chunk option code by reading Section 16.2.

# 15.6.3 Write YAML data to a file and also display it

By default, the content of the cat code chunk will not be displayed in the output document. If you also want to display it after writing it out, set the chunk option class.source to a language name. The language name is used for syntax highlighting. In the example below, we specify the language to be yaml:

```
```{cat, engine.opts=list(file='demo.yml'), class.source='yami'}
a:
  aa: "something"
  bb: 1
b:
  aa: "something else"
  bb: 2
```
```