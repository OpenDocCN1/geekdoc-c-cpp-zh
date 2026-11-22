```
?>
</body>
</html>
```

# CREATING THE DBLIB LIBRARY MODULE

Although I have described several PHP programs in this chapter, most of them are simple. The dblib library code does most of the heavy lifting. Having a library like dblib makes data programming pretty easy, because you don’t have to know all the dblib details to make it work. All you need is a basic understanding of the functions in the library, what each function expects as input, and what it will produce as output.

Although this library has a good amount of code (over 500 lines, in fact), there are no new concepts in the library code. It’s worth looking carefully at this code because it can give you a good idea of how to create your own libraries. You also find there’s no better way to understand the library than to dig around under the hood.

# Setting a CSS Style

Some of the simplest elements can have profound effects. One example of this maxim is the storage of a CSS style in the library code. Each program in the system operates using the style specified in the library. This means you can easily change the look and feel of the entire system by manipulating one CSS file, included in the PHP file as ordinary HTML.

```
<link rel = "stylesheet"
type = "text/css"
href = "dblib.css" />
```

![](bbox=[0.09, 0.65, 0.16, 0.7])

When you include a file, it is interpreted as HTML, not PHP. This means you can place any HTML code in an include file and it is automatically inserted in your output wherever the `include` function occurred. I took advantage of this fact to include a CSS block in the library. If you want PHP code in your library file, surround your CSS with PHP tags (`<?php?>`) in the library file. I didn’t print the CSS code in the book, but be sure to look it over on the CD-ROM if you want to see how I got the visual layout to work.

# Setting Systemwide Variables

Another huge advantage of a library file is the ability to set and use variables that have meaning throughout the entire system. Since each PHP program in the system includes the library, all have access to any variables declared in the library file’s main section. Of course, you need to use the `global` keyword to access a global variable from within a function.