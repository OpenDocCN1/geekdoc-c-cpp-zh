If you get an error using a Mac, use this command in VS Code's Terminal pane:

```
pip3 install html5lib
```

We talk more about pip and Python modules in Book 4. For now, that will get you started with this web-scraping example.

To try the code, open a Jupyter notebook or create a .py file in VS Code and type the following code:

```
# Get request module from url library.
from urllib import request
# This one has handy tools for scraping a web page.
from bs4 import BeautifulSoup
```

Next, you need to tell Python where the page of interest is located on the internet. In this case, the URL is

```
https://freeeasy.ai/scrape_sample.html
```

To see the page, just enter the URL into your browser's address bar, as usual. In the browser, the page looks like any normal web page with some pictures. That's because the web browser shows the rendered URL and not the raw HTML and CSS code. To scrape the page, you'll need to put that URL in your Python code. You can give it a short name, like page_url, by assigning it to a variable:

```
# Sample page for practice.
page_url = 'https://freeeasy.ai/scrape_sample.html'
```

To get the web page at that location into your Python app, create another variable, which we called raw_page, and use the urlopen method of the request module to read in the page:

```
# Open that page.
raw_page = request.urlopen(page_url)
```

To make it relatively easy to parse that page in subsequent code, copy it to a BeautifulSoup object. We named the object soup in our code. You'll also have to tell BeautifulSoup how you want the page parsed. You can use html5lib, like this:

```
# Make a BeautifulSoup object from the html page.
soup = BeautifulSoup(raw_page, 'html5lib')
```