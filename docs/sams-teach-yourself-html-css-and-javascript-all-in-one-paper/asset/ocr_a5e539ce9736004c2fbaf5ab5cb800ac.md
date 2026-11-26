In the previous section, I used the term document root without really explaining what that is all about. The document root of a web server is essentially the trailing slash in the full URL. For instance, if your domain is yourdomain.com and your URL is http://www.yourdomain.com/, the document root is the directory represented by the trailing slash (/). The document root is the starting point of the directory structure you create on your web server; it is the place where the web server begins looking for files requested by the web browser.

If you put the sample.html file in your document root as previously directed, you will be able to access it via a web browser at the following URL:

```
http://www.yourdomain.com/sample.html
```

If you were to enter this URL into your web browser, you would see the rendered sample.html file, as shown in Figure 1.7.

![](bbox=[0.105, 0.452, 0.495, 0.652])

FIGURE 1.7 The sample.html file accessed via a web browser.

However, if you created a new directory within the document root and put the sample.html file in that directory, the file would be accessed at this URL:

```
http://www.yourdomain.com/newdirectory/sample.html
```

If you put the sample.html file in the directory you originally saw upon connecting to your server—that is, you did not change directories and place the file in your document root—the sample.html file would not be accessible from your web server at any URL. The file will still be on the machine that you know as your web server, but because the file is not in the document root—where the server software starts looking for files—it will never be accessible to anyone via a web browser.