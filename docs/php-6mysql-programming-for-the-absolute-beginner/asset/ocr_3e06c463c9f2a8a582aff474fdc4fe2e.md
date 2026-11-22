```
```
print "<div class = \"item\">\n";
include ($xml->content);
print "</div>\n";
} // end if
?>
</body>
</html>
```
```

The first step is determining if an XML file has been sent through the $theXML parameter. If not, a default value of main.xml is defined. This, of course, presumes that a copy of main.xml is available and properly formatted. If the program is called with some other XML file as its parameter, that file is interpreted instead.

I then attempt to open the XML file. If the simplexml_load_file command is unsuccessful, it returns the value FALSE. The program reports this failure if it occurs. If it does not fail, the program creates a page based on the parameters indicated in this file. I expect a page with five parameters (top, css, title, menu, and content), but I could easily modify the program to accept as many parameters as you want. I ignored the title parameter in this particular program version because I have the page title already stored in top.html.

The program includes all the files indicated in the XML code, incorporating them in CSS styles when appropriate.

# SUMMARY

Content management systems can help automate your website's creation. CMS tools allow you to build powerful multipart web documents, combining pages with a single style and layout. You learned how to install and customize the popular PHP-Nuke CMS. You also learned how to build a very basic CMS of your own using GET parameters to customize your page. You learned about XML and how to use the simpleXML tools to parse any XML files you encounter. Finally, you learned how to combine your newfound XML skills with CMS to build an XML-aware CMS.