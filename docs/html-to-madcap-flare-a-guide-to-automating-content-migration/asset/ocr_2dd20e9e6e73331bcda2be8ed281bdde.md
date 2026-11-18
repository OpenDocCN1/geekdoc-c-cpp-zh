select the Open With option (see Figure 3.1).

# Figure 3.1 – Using an external editor

![](bbox=[0.05, 0.1, 0.6, 0.32])

In addition to editing content files using an external editor, you can open and edit any XML file that is accessible in the Flare UI. For example, you can edit glossaries or table of contents files. Simply right click a file, and you should see the same pop-up menu options shown in Figure 3.1.

In order for an application to appear in the list associated with the Open With menu option, you must first have used that application to open a file of that type outside the Flare interface.

If you don't already use an XML editor, you can find an overview of available editors here: Comparison of XML editors (Wikipedia).

# External editors and print output

Carriage returns or additional spaces between words inside header tags are not a concern when you are creating HTML output. However, they may show up in PDF output as unwanted white space, especially in the bookmarks sidebar in PDF readers. This can also happen with non-verbatim tags, for example, with <p> tags inside tables.

This problem is especially likely to occur if you use an external editor, so if you plan to edit text outside the Flare editor, watch out for this issue and be careful with white space.

# 3.7. PHP

PHP is a web development language, but it also works well as a command-line scripting language. PHP incorporates an excellent XML library, so it is an ideal tool for manipulating XML. If you are familiar with HTML and CSS, you may also be familiar with PHP. The scripts in this book use PHP, so you must have PHP installed to use them.

All of the scripts in this book will work with the latest stable version of PHP, which you