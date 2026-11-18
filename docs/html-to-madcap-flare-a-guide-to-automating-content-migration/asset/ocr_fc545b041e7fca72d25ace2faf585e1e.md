# Chapter 11. Scripting Tasks

Because Flare files are XML files, you can use scripts to perform tasks that either can’t be performed through the user interface or would be very tedious if done that way. In this chapter, I will explore several tasks that can be automated with scripts, including removing empty <p> tags, formatting JSON code, and changing XML comments into Flare annotations.

The scripts presented here can be used with any well-formed HTML file, not just files produced by Flare. And as long as your files are well-formed, they do not have to be valid XHTML. For example, they can be missing a <head> tag, or they can contain Flare proprietary markup.

For this reason, these scripts can be used either before or after import. However, be aware that the script to create annotations adds proprietary Flare markup, which will inhibit the functionality of tools such as tidy.

Ant can help you automate the execution of scripts (for details, see Appendix A, Using Apache Ant with Flare). If you are running Flare version 2016 r2, Section 11.7, “Pre/Post Build Processes (Flare 2016 r2 and later)” describes how you can automatically trigger scripts before every documentation build.

# 11.1. Removing empty <p> tags

When you convert documents to HTML format, the converter may create empty <p> tags. The Flare XML editor sometimes creates empty <p> tags, too. The tidy utility has an option to remove empty paragraphs, but you cannot use tidy with HTML files that include proprietary MadCap XML. Therefore, it is handy to have a script to do this.

# Note

The Flare XML editor may create empty paragraphs with a class attribute that indicates page breaks, and it sometimes creates an empty paragraph with an id attribute. To preserve this information, this script does not remove <p> tags that contain attributes.

The script in Example 11.1 removes empty <p> tags from every HTML file in the current directory and outputs a message when each file is updated.

# Example 11.1 – Script to remove empty <p> tags

```
<?php
/**
* In Flare it is easy to accidentally create empty
* <p> tags (or <p> tags with only an nbsp).
* Search current directory for empty <p> tags
```