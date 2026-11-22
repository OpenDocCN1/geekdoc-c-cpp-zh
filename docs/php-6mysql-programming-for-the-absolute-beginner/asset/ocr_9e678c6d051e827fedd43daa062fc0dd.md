# IN THE REAL WORLD

This particular application is silly and pointless, but the ability to replace all occurrences of one string with another in a text file is useful in a variety of circumstances. For example, you could replace every occurrence of the left brace (<) character in an HTML document with the &lt; sequence. This results in a source code listing that’s directly viewable on the browser. You might use such technology for form letters, taking information in a text template and replacing it with values pulled from the user or another file.

# WORKING WITH DIRECTORY INFORMATION

When you are working with file systems, you often need to work with the directory structure that contains the files. PHP contains several commands that assist in directory manipulation.

# Introducing the imageIndex.php Program

The imageIndex.php program featured in Figure 6.8 is a simple utility that generates an index of all .jpg and .gif image files in a particular directory.

Anytime the user clicks a thumbnail, a full version of the image is displayed. The techniques that display the images can be used to get selected file sets from any directory. The imageIndex.php program automatically generates a thumbnail page based on all the image files in a particular directory.

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>imageIndex</title>
</head>
<body>
<?php
// image index
// generates an index file containing all images in a particular directory
//point to whatever directory you wish to index.
```