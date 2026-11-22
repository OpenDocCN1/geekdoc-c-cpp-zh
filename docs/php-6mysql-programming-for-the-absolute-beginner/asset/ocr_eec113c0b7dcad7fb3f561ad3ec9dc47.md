```
?>
</div>
```

```
</body>
</html>
```

The page is basic HTML. It contains one div element with a custom style setting up a border around the day's tip. Inside the div element, I added PHP code with the <?php and ?> devices. This code calls one PHP function called readfile(). The readfile() command takes as an argument the name of some file. It reads that file's contents and displays them on the page as if it were HTML. As soon as that line of code stops executing (the text in the tips.txt file has been printed to the web browser), the ?> symbol indicates that the PHP coding is finished and the rest of the page will be typical HTML.

![](bbox=[0.05, 0.41, 0.16, 0.48])

This program assumes you have a plain text file called "tips.txt" in the same directory as your program with a tip inside it. If you don't have this file, you'll get an error.

# ## SUMMARY

You've already come a very long way. You've learned or reviewed all the main HTML objects. You installed a web server on your computer. You added PHP. You changed the Apache configuration to recognize PHP. You saw how PHP code can be integrated into an HTML document. You learned how to change the configuration file for PHP to incorporate various extensions. Finally, you created your first page, which includes all these elements. You should be proud of your efforts already. In the next chapter, you more fully explore the relationship between PHP and HTML and learn how to use variables and input to make your pages do interesting things.

# ## CHALLENGES

+   1. Find a web server with PHP support and create an account on it.
+   2. Install Apache, PHP, and MySQL on your own system.
+   3. Create a PHP page that displays phpinfo() results.
+   4. Review XHTML and CSS standards. Build a sample page using XHTML strict and CSS (especially if you are unfamiliar with these technologies).