
![](img/dcee1ad8be3cf272156328b546ca6285_343_0.png)

FIGURE 3-3: Inspecting HTTP headers with Google Chrome.

![](img/dcee1ad8be3cf272156328b546ca6285_343_1.png)

FIGURE 3-4: HTTP headers.

## Common HTTP Status Codes

| Code | Meaning | Reason |
| :--- | :--- | :--- |
| 200 | Okay | No problems. |
| 400 | Bad Request | Server is available, but can't make sense of your request, usually because there's something wrong with your URL. |
| 403 | Forbidden | Site has detected you're accessing it programmatically, and doesn't allow that. |
| 404 | Not found | Either the URL is wrong, or the URL is right but the content that was there originally isn't there anymore. |

All of what we've been telling you here matters because it's all related to accessing the Web programmatically with Python, as you'll see next.

## Opening a URL from Python

To access the Web from within a Python program, you need to use aspects of the urllib package. The name urllib is short for URL Library. This one library actually consists of modules, each of which provides capabilities that are useful for different aspects of accessing the Internet programmatically. Table 3-2 summarizes the packages.

**TABLE 3-2 Packages from the Python urllib Library**

| Package | Purpose |
|---|---|
| request | Use this to open URLs |
| response | Internal code that handles the response that arrived; you don't need to work with that directly |
| error | Handles request exceptions |
| parse | Breaks up the url into smaller chunks |
| robotparser | Analyzes a site's robots.txt file, which grants permissions to bots that are trying to access the site programmatically |

Most of the time you'll likely work with the request module, because that's the one that allows you to open resources from the Internet. The syntax for accessing a simple package from a library is

```
from library import module
```

... where library is the name of the larger library, and module is the name of the specific module. To access the capabilities of the response module of urllib, use this syntax at the top of your code (the comment above the code is optional):

```
# import the request module from urllib library.
from urllib import request
```

To open a web page, use this syntax:

```
variablename = request.urlopen(url)
```

Replace `variablename` with any variable name of your own choosing. Request `url` with the URL of the resource you want to access. You must enclose it in single- or double-quotation marks unless it’s stored in a variable. If the URL is already stored in some variable, then just the variable name without quotation marks will work.

When running the code, the result will be an `HTTPResponse` object.

As an example, here is some code you can run in a Jupyter notebook or any .py file to access a sample HTML page Alan added to his own site just for this purpose:

```python
# import the request module from urllib library
from urllib import request
# URL (address) of the desired page.
sample_url = 'https://alansimpson.me/python/sample.html'
# Request the page and put it in a variables named the page.
thepage = request.urlopen(sample_url)
# Put the response code in a variable named status.
status = thepage.code
# What is the data type of the page?
print(type(thepage))
# What is the status code?
print(status)
```

Running this code displays this output:

```
<class 'http.client.HTTPResponse'>
200
```

This is telling you that the variable named `thepage` contains an `http.client.HTTPResponse` object . . . which is everything the server sent back in response to the request. The `200` is the status code that’s telling you all went well.

## Posting to the Web with Python

Not all attempts to access web resources will go as smoothly as the previous example. For example, type this URL into your browser’s Address bar, and press Enter:

```
https://www.google.com/search?q=python+web+scraping+tutorial
```

Google returns a search result of many pages and videos that contain the words `python web scraping tutorial`. If you look at the Address bar, you may notice that the URL you typed has changed slightly and that blank spaces have all be replaced with %20, as in the following line of code:

```
https://www.google.com/search?q=python%20web%20scraping%20tutorial
```

That %20 is the ASCII code, in hex, for a space, and the browser just does that to avoid sending the actual spaces in the URL. Not a big deal.

So now, let's see what happens if you run the same code as above but with the Google URL rather than the original URL. Here is that code:

```
from urllib import request
# URL (address) of the desired page.
sample_url = 'https://www.google.com/search?q=python%20web%20scraping%20tutorial'
# Request the page and put it in a variables named the page.
thepage = request.urlopen(sample_url)
# Put the response code in a variable named status.
status = thepage.code
# What is the data type of the page?
print(type(thepage))
# What is the status code?
print(status)
```

When you run this code, things don't go so smoothly. You may see several error messages, but the most important one is the one that usually reads something like this:

```
HTTPError: HTTP Error 403: Forbidden
```

The "error" isn't with your coding. Rather, it's an HTTP error. Specifically, it's error number 403 for "Forbidden." Basically your code worked. That is, the URL was sent to Google. But Google replied with "Sorry, you can search our site from your browser, but not from Python code like that." Google isn't the only site that does that. Many big sites reject attempts to access their content programmatically, in part to protect their rights to their own content, and in part to have some control over the incoming traffic.

The good news is, sites that don't allow you to post directly using Python or some other programming language often do allow you to post content. But you have to do so through their API (application programming interface). You can still use Python as your programming language. You just have to abide by their rules when doing so.

An easy way to find out whether a site has such an API is to simply Google your intention and language. For example, post to facebook with python or post to twitter with python or something like that. We won't attempt to provide an example here of actually doing such a thing, because they tend to change the rules often and anything we say may be outdated by the time you read this. But a Google search should get you want you need to know. If you get lots of results, focus on the ones that were posted most recently.

## Scraping the Web with Python

Whenever you request a page from the Web, it's delivered to you as a web page usually consisting of HTML and content. The HTML is markup code that, in conjunction with another language called CSS, tells the browser how to display the content in terms of size, position, font, images, and all other such visual, stylistic matters. In our web browser, you don't see that HTML or CSS code. You see only the content, which is generally contained within blocks of HTML code in the page.

As a working example we're going to use the relatively simple page shown in Figure 3-5.

![](img/dcee1ad8be3cf272156328b546ca6285_347_0.png)

FIGURE 3-5: Sample page used for web scraping.

The code that tells the browser how to display that page's content isn't visible in the browser, unless you view the source code. In most browsers, you can't do that by pressing the F12 key or by right-clicking an empty spot on the page and choosing View Source or Inspect or some other such option, depending on the brand and version you're using. In most web pages, the real content — the stuff you see in the browser — is between the <body> ... </body> tags. Within the body of the page, there may be sections for a header, navigation bar footer, perhaps ads, or whatever. In that particular page, the real “meat” of the content is between <article> ... </article> tags. Each card that you see in the browser is defined as a link in <a> ... </a> tags.

Figure 3-6 shows some of the HTML code for the page in Figure 3-3. We’re only showing code for the first two links in the page, but all the links follow the same structure. And they are all contained within the section denoted by a pair of <article> ... </article> tags.

```
body:
  <div class="python beginner cheat-sheet">
    <div class="header">
      <a href="http://www.aeriscrafter.com/python-3-reference-cheat-sheet-for-beginners/">
        <img src="http://datacamp-community-prod.s3.amazonaws.com/images/51424242-4e9d-4e1e-9e1e-9e1e9e1e9e1e.png" alt="Python Beginner Cheat Sheet">
      </a>
      <a href="http://www.aeriscrafter.com/python-3-reference-cheat-sheet-for-beginners/">
        <img src="http://datacamp-community-prod.s3.amazonaws.com/images/51424242-4e9d-4e1e-9e1e-9e1e9e1e9e1e.png" alt="Python Beginner Cheat Sheet">
      </a>
    </div>
  </div>
</article>
</body>
```

Notice that each link consists of several tags, as summarized here:

- <a> ... </a>: The a (sometimes called anchor) tags define where the browser should take the user when they click the link. The href= part of the <a> tag is the exact URL of the page to which the user should be taken.
- : The img tag defines the image that shows for each link. The src= attribute in that tag defines the source of the image — in other words, the exact location and filename to show for that link.
- <span> ... </span>: At the bottom of the link is some text enclosed in <span> ... </span> tags. That text appears at the bottom of each link as white text against a black background.

The term web scraping refers to opening a web page, in order to pick its information apart programmatically for use in some other manner. Python has great web scraping capabilities, and this is a hot topic most people want to learn about. So for the first parts of this chapter we’ll focus on that, using the sample page we just showed you as our working example.

![](img/dcee1ad8be3cf272156328b546ca6285_348_0.png)

The term screen scraping is also used as a synonym for web scraping. Though, as you’ll see here, you’re not actually scraping content from the computer screen. You’re scraping it from the file that gets sent to the browser so that the browser can display the information on your screen.
