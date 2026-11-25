If you use RStudio, you can click the menu Knit with Parameters behind the Knit button. Figure 17.1 shows an example GUI for parameters.

For more information on parameterized reports, you may read Chapter 15³ of the R Markdown Definitive Guide (Xie et al., 2018).

# 17.5 Customizethe Knit button(*)

When you click the Knit button in RStudio, it will call the rmarkdown::render() function in a new R session and output a file of the same base name as the input file in the same directory. For example, knitting example.Rmd with the output format html_document will create an output file example.html.

³https://bookdown.org/yihui/rmarkdown/parameterized-reports.html

![](bbox=[0.06, 0.43, 0.94, 0.81])

FIGURE 17.1 Knit an R Markdown document with parameters that you can input from a GUI.

There may be situations in which we want to customize how the document is rendered. For example, perhaps we would like the rendered document to contain the current date, or would like to output the compiled report into a different directory. Although we can achieve these goals by calling rmarkdown::render() (see Section 17.3) with the appropriate output_file