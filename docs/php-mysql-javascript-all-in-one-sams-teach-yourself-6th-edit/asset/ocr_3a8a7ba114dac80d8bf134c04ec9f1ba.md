The <p></p> tag pair in Listing 2.1 encloses a paragraph of text. You should enclose your chunks of text in the appropriate container elements whenever possible; you’ll learn more about container elements as you move forward in your lessons.

# Using Hyperlinks in Web Pages

There is no rule that says you have to include links in your web content, but you would be hard-pressed to find a website that doesn’t include at least one link either to another page on the same domain (for example, yourdomain.com), another domain, or even the same page. Links are all over the web, but it is important to understand a little bit of the “under the hood” details of links.

When files are part of the same domain, you can link to them by simply providing the name of the file in the href attribute of the <a> tag. An attribute is an extra piece of information associated with a tag that provides further details about the tag. For example, the href attribute of the <a> tag identifies the address of the page to which you are linking.

When you have more than a few pages, or when you start to have an organizational structure to the content in your site, you should put your files into directories (or folders, if you will) whose names reflect the content within them. For example, all your images could be in an images directory, company information could be in an about directory, and so on. Regardless of how you organize your documents within your own web server, you can use relative addresses, which include only enough information to find one page from another. A relative address describes the path from one web page to another, instead of a full (or absolute) Internet address which includes the full protocol (http or https) and the domain name (like www.yourdomain.com).

As you recall from Chapter 1, “Understanding How the Web Works,” the document root of your web server is the directory designated as the top-level directory for your web content. In web addresses, that document root is represented by the forward slash (/). All subsequent levels of directories are separated by the same type of forward slash. Here’s an example:

```
/directory/subdirectory/subdirectory/
```

# CAUTION

The forward slash (/) is always used to separate directories in HTML. Don’t use the backslash (\), which is normally used in Windows) to separate your directories. Remember, everything on the Web moves forward, so use forward slashes.

Suppose you are creating a page named zoo.html in your document root, and you want to include a link to pages named african.html and asian.html in the elephants subdirectory. The links would look like the following:

```
<a href="elephants/african.html">Learn about African elephants.</a>
```

```
<a href="elephants/asian.html">Learn about Asian elephants.</a>
```