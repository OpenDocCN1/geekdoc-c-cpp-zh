```
document.querySelectorAll('pre:not([class])');
```

The CSS selector pre:not([class]) means all <pre> elements without the class attribute. You can also select other types of elements. For more about CSS selectors, see https://www.w3schools.com/css/css_selectors.asp. For more about the HTML tags <details> and <summary>, see https://www.w3schools.com/tags/tag_details.asp.

# 7.13 Sharing HTML output on the web

One appealing aspect of rendering R Markdown to HTML files is that it is very easy to host these files on the Internet and share them just as one shares any other website. This section briefly summarizes numerous options for sharing the HTML documents that you have created.

# 7.13.1 R-specific services

RStudio offers a number of services for publishing various types of content created in R Markdown to the Internet. These services make it particularly easy to publish content by using the RStudio IDE or the rsconnect package (Allaire, 2019).

+   • **RPubs**<sup>4</sup> enables free hosting of static single-file R Markdown content. It is easy to publish via the Publish button in the RStudio IDE or the rsconnect::rpubsUpload() function. Please see the “Getting Started” page (https://rpubs.com/about/getting-started) for more details.

<sup>4</sup>https://rpubs.com

+   • **ShinyApps.io**<sup>5</sup> allows for hosting dynamic content that requires a server to run R. For example, one can host interactive R Markdown documents that include Shiny components.<sup>6</sup> ShinyApps.io is an analog to RPubs for Shiny applications. Apps and interactive R Markdown documents can be published using the push-button in the RStudio IDE or the rsconnect::deployApp() function. See the user guide (https://docs.rstudio.com/shinyapps.io/) for more details.

+   • **bookdown.org**<sup>7</sup> offers free hosting specifically for books written with the **bookdown** package. You may easily publish static output files of your book using the bookdown::publish_book() function.

+   • **RStudio Connect**<sup>8</sup> is an enterprise product that organizations may run on their own