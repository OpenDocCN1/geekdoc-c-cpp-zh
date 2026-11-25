```
pdf_document:
 includes:
 in_header: preamble.tex
 ---
```

Next we will demonstrate a few more advanced custom blocks that use custom CSS rules and LaTeX environments. You may find an additional example in Section 5.8, in which we arranged multiple blocks in a multi-column layout.

# 9.6.2 Adding a shaded box

First, we show how to include content in a shaded box. The box has a black background with an orange frame with rounded corners. The text in the box is in white.

For HTML output, we define these rules in a CSS file. If you are unfamiliar with CSS, there are plenty of free online tutorials, e.g., https://www.w3schools.com/css/.

```
w3schools.com/css/ .blackbox {
 padding: 1em;
 background: black;
 color: white;
 border: 2px solid orange;
 border-radius: 10px;
 }
 .center {
 text-align: center;
 }
```

For LaTeX output, we create a new environment named blackbox and based on the LaTeX package framed, with a black background and white text:

```
\usepackage{color}
\usepackage{framed}
\setlength{\fboxsep}{.8em}
\newenvironment{blackbox}{
 \definecolor{shadecolor}{rgb}{0, 0, 0} % black
 \color{white}
 \begin{shaded}}
 {\end{shaded}}
```

We used the framed package in this book because it is fairly lightweight, but it is not