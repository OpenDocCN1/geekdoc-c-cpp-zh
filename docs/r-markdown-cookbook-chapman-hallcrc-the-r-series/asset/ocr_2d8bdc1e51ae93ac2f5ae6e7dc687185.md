knitr : opts_knit$set (root.dir) to change the working directory for code chunks in knitr.

+   Using the project directory as the working directory requires an obvious assumption: you have to use a project (e.g., an RStudio project or a version control project) in the first place, which could be a disadvantage of this approach. The advantage of this type of working directory is that all relative paths in any Rmd document are relative to the project root directory, so you do not need to think where your Rmd file is located in the project or adjust the relative paths of other files accordingly. This type of working directory is advocated by the here package (Müller, 2017), which provides the function here() : here () to return an absolute path by resolving a relative path passed to it (remember that the relative path is relative to the project root). The disadvantage is that when you move the referenced file together with the Rmd file to another location in the project, you need to update the referenced path in the Rmd document. When you share the Rmd file with other people, you also have to share the whole project.

These types of paths are similar to absolute paths without the protocol or domain in HTML. For example, an image <img src='/foo/bar.png' /> on the page https://www.example.org/path/to/page.html refers to the image under the root directory of the website, i.e., https://www.example.org/foo/bar.png. The leading / in the src attribute of the image indicates the root directory of the website. If you want to learn more (or further confuse yourself) about absolute and relative paths in HTML, please see Appendix B.1 of the blogdown book¹ (Xie et al., 2017).

The working directory pain mainly arises from this question when dealing with relative paths: relative to what? As we mentioned earlier, different people have different preferences, and there is not an absolutely right answer.

^https://bookdown.org/yihui/blogdown/html.html

![](bbox=[0.05, 0.69, 0.95, 0.84])

FIGURE 16.3 Autocomplete file paths in an Rmd document in RStudio.