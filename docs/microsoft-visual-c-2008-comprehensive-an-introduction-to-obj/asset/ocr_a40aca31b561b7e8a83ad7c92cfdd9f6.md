12. Locate the **Students.xml** file on your computer and open it in a text editor. Verify that the file data represents the values you typed in the interactive program. Figure 17-38 shows the first part of a typical file when it is opened in Notepad.

![](bbox=[0.19, 0.19, 0.97, 0.47])

Figure 17-38 First part of Students.xml in Notepad

# # CREATING A STYLESHEET TO USE WITH AN XML FILE

In the next steps, you will create a stylesheet that can be used to attractively display the Students.xml file created in the last steps.

**To create a stylesheet for the Students.xml file:**

+   1. Open a new file in your text editor. Enter the following tags that will surround the stylesheet instructions, including the `xml version`, `stylesheet`, and `template` attributes. Include the end tags that correspond to the opening tags for the stylesheet and template. The rest of the document that you enter in the following steps will be placed between these opening and closing tags.

```
<?xml version="1.0"?>
<xsl:stylesheet version="1.0"
xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
<xsl:template match="/">
More code will go here.
</xsl:template>
</xsl:stylesheet>
```

> > **NOTE**
> > Many people who write XML documents automatically include a comment line that tells them when they wrote an opening tag. That way, they are less likely to make the mistake of omitting one.