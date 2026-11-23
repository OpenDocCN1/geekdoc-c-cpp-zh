
and want to reverse the assignments like so:

```VB
product.Description = Description
product.Quantity = Quantity
product.SellPrice = SellPrice
```

```C#
product.Description = Description;
product.Quantity = Quantity;
product.SellPrice = SellPrice;
```

This would be a perfect use for performing a Quick Replace with regular expressions rather than modifying each line of code manually. Be sure you select Use Regular Expressions in the Find Options, and enter the following as the Find What text:

```VB
{<.*} = {.*}
```

```C#
{<.*} = {.*};
```

and the following as the Replace With text:

```VB
\2 = \1
```

```C#
\2 = \1;
```

As a brief explanation, you are searching for two groups (defined by the curly brackets) separated by an equals sign. The first group is searching for the first character of a word (<) and then any characters (.*). The second group is searching for any characters until an end-of-line character is found in the VB example or a semicolon is found in the C# example. Then when you do the replace, you are simply inserting the characters from the second group found in its place, an equals sign (surrounded by a space on each side), and then the characters from the first group found (followed by a semicolon in the C# example).

If you aren’t familiar with regular expressions, it may take some time to get your head around it, but it is a quick-and-easy way to perform an otherwise rather mundane manual process.

## Results Window

When you perform a Find in Files action, results display in one of two Find Results windows. These appear as open tool windows docked to the bottom of the IDE workspace. For each line that contains the search criteria, the results window displays a full line of information, containing the filename and path, the line number that contained the match, and the actual line of text itself, so you can instantly see the context (see Figure 5-7).

![](img/4b094f2fedf2a850ca45ab75a3c83389_194_0.png)

### FIGURE 5-7

In the top left corner of each results window is a small toolbar, as shown in Figure 5-7 and magnified in Figure 5-8, for navigation within the results. These commands are also accessible through a context menu.

![](img/4b094f2fedf2a850ca45ab75a3c83389_194_1.png)

### FIGURE 5-8

Simply double-click a specific match to navigate to that line of code.

## Replace in Files

Although it’s useful to search a large number of files and find a number of matches to your search criteria, even better is the Replace in Files action. Accessed via the keyboard shortcut Ctrl+Shift+H or the drop-down arrow next to Quick Replace, Replace in Files performs in much the same way as Find in Files, with all the same options. The main difference is that you can enable an additional Results option when you’re replacing files. When you perform a mass replacement action like this, it can be handy to have a final confirmation before committing changes. To have this sanity check available to you, select the Keep Modified Files Open After Replace All check box (shown at the bottom of Figure 5-9).

![](img/4b094f2fedf2a850ca45ab75a3c83389_195_0.png)

### FIGURE 5-9

Note that this feature works only when you use Replace All; if you just click Replace, Visual Studio opens the file containing the next match and leaves the file open in the IDE anyway.

> WARNING
> 
> Important: If you leave the Keep Modified Files Open After Replace All option unchecked and perform a mass replacement on a large number of files, they will be changed permanently without your having of any recourse to an undo action. Be very sure that you know what you're doing.

Regardless of whether or not you have this option checked, after performing a Replace All action, Visual Studio reports back to you how many changes were made. If you don't want to see this dialog box, you have an option to hide the dialog with future searches.

## ACCESSING HELP

You are exposed to a wide range of technologies as a developer. Not only do they evolve at a rapid pace, but you are also constantly bombarded with additional new technologies that you must get up to speed on quickly. It's impossible to know everything about these technologies, and being a developer involves constantly learning. Often, knowing how to find information on using these technologies is as important a skill as actually implementing them. Luckily, you can choose from a multitude of information sources on these technologies. The inclusion of IntelliSense into IDEs over a decade ago was one of the most useful tools to help developers write code, but it's rarely a substitute for a full-blown help system that provides all the ins and outs of a technology. Visual Studio's help system provides this support for developers.

The easiest way to get help for Visual Studio 2017 is to use the same method you would use for almost every Windows application ever created: Press the F1 key, the universal shortcut key for help. Visual Studio 2017's help system uses Microsoft Help Viewer 2. Rather than using a special "shell" to host the help and enable you to navigate around and search it, the help system runs in a browser window. To support some of the more complex features of the help system such as the search functionality (when using the offline help) there is a help listener application that runs in your system tray and serves these requests. The address in the browser’s address bar points to a local web server on your machine. The online and offline help modes look and behave similarly to one another, but this chapter specifically focuses on the offline help.

> **NOTE**
> 
> You may find that you receive a Service Unavailable message when using the help system. The likely cause of this error is that the help listener is no longer running in your system tray. Simply open the help system from within Visual Studio and the help listener automatically starts again.

The help system in Visual Studio is contextual. This means that if, for example, the cursor is currently positioned on a XAML tag in a Windows Store project and you press F1, the help window opens immediately with a mini-tutorial about what the class is and how to use it, as shown in Figure 5-10.

![](img/4b094f2fedf2a850ca45ab75a3c83389_197_0.png)

### FIGURE 5-10

This is incredibly useful because more often than not if you simply press F1, the help system navigates directly to the help topic that deals with the problem you're currently researching.

However, in some situations you want to go directly to the table of contents within the help system. Visual Studio 2017 enables you to do this through the View Help menu item in its main Help menu (see Figure 5-11).

![](img/4b094f2fedf2a850ca45ab75a3c83389_198_0.png)

### FIGURE 5-11

In addition to the several help links, you also have shortcuts to MSDN forums and for reporting a bug.

## Navigating and Searching the Help System

Navigating through the help system should be familiar because it is essentially the same as navigating the MSDN documentation on the web. On the left side of the browser window, you can find links to pages in the same part of the help system as the page currently viewed. You can also find links that might be related to the current page. In the top left of the browser window, you can find a search textbox. Enter your search query here (in much the same way you would in a search engine such as Google or Bing). This search is a full text search of the pages in the help system, and your query does not necessarily need to appear in the title of the pages. This takes you to the results, which are again provided in a manner similar to the results from a search engine. A one-line extract from the page of each result displays to help you determine if it is the article you are after, and you can click through to view the corresponding page.

## Configuring the Help System

When you first start using the help system, it’s a good idea to configure it to your needs. To do so, select the Help > Set Help Preferences menu. The menu provides two options: Use Online Help and Use Local Help. The first option, Use Online Help, sets the help system to use the MSDN documentation on the web. Now pressing F1 or opening the help from the Help menu automatically navigates to the appropriate page in the documentation on MSDN online (for the current context in Visual Studio). Selecting the Use Local Help option navigates to the appropriate page in the documentation installed locally (assuming that the documentation has actually been installed on your machine). The advantage of the online help over the offline help is that it is always up to date and won’t consume space on your hard drive (assuming you don’t install the help content). The disadvantage is that you must always have an active Internet connection, and at times (depending on your bandwidth) it may be slower than the offline version to access. Essentially it is a trade-off, and you must choose the most appropriate option for your work environment.

With the Use Local Help option selected, using F1 or opening help from the Help menu launches the Help Viewer. This viewer (refer to Figure 5-10) provides a user experience roughly the same as the Web documentation (navigation on the left, body of the content on the right).

The final option in the Help menu is Add and Remove Local Help Content, which enables you to remove product documentation sets from your local disk and free some disk space. The screen shows the documentation sets currently installed, and you can uninstall a documentation set by pressing the Remove hyperlink button next to its name.

## SUMMARY
