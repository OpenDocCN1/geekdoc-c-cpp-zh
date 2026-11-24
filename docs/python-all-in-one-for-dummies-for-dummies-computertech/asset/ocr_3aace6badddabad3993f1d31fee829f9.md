All of what we've been telling you here matters because it's all related to accessing the Web programmatically with Python, as you'll see next.

# # Opening a URL from Python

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