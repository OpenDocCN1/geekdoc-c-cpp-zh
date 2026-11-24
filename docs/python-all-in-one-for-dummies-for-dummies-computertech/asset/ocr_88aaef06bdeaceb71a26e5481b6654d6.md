version you're using. In most web pages, the real content — the stuff you see in the browser — is between the <body> ... </body> tags. Within the body of the page, there may be sections for a header, navigation bar footer, perhaps ads, or whatever. In that particular page, the real “meat” of the content is between <article> ... </article> tags. Each card that you see in the browser is defined as a link in <a> ... </a> tags.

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

+   >> <a> ... </a>: The a (sometimes called anchor) tags define where the browser should take the user when they click the link. The href= part of the <a> tag is the exact URL of the page to which the user should be taken.
+   >> <img>: The img tag defines the image that shows for each link. The src= attribute in that tag defines the source of the image — in other words, the exact location and filename to show for that link.
+   >> <span> ... </span>: At the bottom of the link is some text enclosed in <span> ... </span> tags. That text appears at the bottom of each link as white text against a black background.

The term web scraping refers to opening a web page, in order to pick its information apart programmatically for use in some other manner. Python has great web scraping capabilities, and this is a hot topic most people want to learn about. So for the first parts of this chapter we’ll focus on that, using the sample page we just showed you as our working example.

![](bbox=[0.12, 0.8, 0.2, 0.88])

The term screen scraping is also used as a synonym for web scraping. Though, as you’ll see here, you’re not actually scraping content from the computer screen. You’re scraping it from the file that gets sent to the browser so that the browser can display the information on your screen.