2.26. Read the W3C documentation at [W3C-HTML-4.01] on the base element in HTML, and then answer the following question: A collection of web pages has URLs of the form http://www.example.com/pagenum.html, where num is a different number for each page. You want to edit one of the pages, store it in a directory on your machine, and test the modified page. All of the other pages should remain on the web server, not copied to your machine. The modified page contains several relative URLs of the form pagenum.html. What statement would you add to the modified page so that these relative URLs refer to the appropriate pages on the web server?

2.27. The HTML tabindex attribute is used to establish a tab order among certain elements, primarily form controls such as input. That is, the tabindex attribute can be used to define the order in which certain elements will be visited as a user presses the Tab key on the keyboard.

+   (a) To which elements does the tabindex apply in XHTML 1.0 Strict? Note: This is not exactly the same set of elements as those listed in [W3C-HTML-4.01]. Instead, you should examine [W3C-XHTML-1DTDS].

+   (b) Provide tabindex attribute specifications that will define the tab order for the following markup to be input elements named username and password, in that order; then the submit button; and finally the anchor element:

```
<form action="">
<fieldset>
<legend>
Enter data here
</legend>
<label>User name:
<input type="text" name="username" />
</label>
<a href="http://www.example.org/help">I forgot my username/
password</a>
<br />
<label>Password:
<input type="password" name="password" />
</label>
<br />
<input type="submit" name="login" value="Log me in" />
</fieldset>
</form>
```

# 2.28. The HTML meta element.

+   (a) Research the HTML meta element, and briefly describe two uses for it (other than the one mentioned in the next part of this question). Give URLs for Web pages that use the element in each way.

+   (b) Exercise 1.34 in Chapter 4 described the concept of a software robot. Read the second part of Section 4.1 of Appendix B of the HTML 4.01 Recommendation ([W3C-HTML-4.01]) and explain how you would use the meta element in XHTML 1.0 Strict, in order to request that robots not crawl the document. Note that the examples in [W3C-HTML-4.01] are not valid XHTML. (See http://www.robots.txt.org/wc/exclusion.html#meta for more information on this form of robot exclusion.)