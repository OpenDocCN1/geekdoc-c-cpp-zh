An easy way to find out whether a site has such an API is to simply Google your intention and language. For example, post to facebook with python or post to twitter with python or something like that. We won't attempt to provide an example here of actually doing such a thing, because they tend to change the rules often and anything we say may be outdated by the time you read this. But a Google search should get you want you need to know. If you get lots of results, focus on the ones that were posted most recently.

# Scraping the Web with Python

Whenever you request a page from the Web, it's delivered to you as a web page usually consisting of HTML and content. The HTML is markup code that, in conjunction with another language called CSS, tells the browser how to display the content in terms of size, position, font, images, and all other such visual, stylistic matters. In our web browser, you don't see that HTML or CSS code. You see only the content, which is generally contained within blocks of HTML code in the page.

As a working example we're going to use the relatively simple page shown in Figure 3-5.

![](bbox=[0.243, 0.5, 0.923, 0.793])

FIGURE 3-5: Sample page used for web scraping.

The code that tells the browser how to display that page's content isn't visible in the browser, unless you view the source code. In most browsers, you can't do that by pressing the F12 key or by right-clicking an empty spot on the page and choosing View Source or Inspect or some other such option, depending on the brand and