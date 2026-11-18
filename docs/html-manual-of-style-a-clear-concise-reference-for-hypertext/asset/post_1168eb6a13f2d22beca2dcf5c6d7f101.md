
## ORGANIZATION AND NAVIGATION

Website organization and navigation go hand in hand. A site that is well organized is usually easy to navigate. Pages have names that make sense, and files are organized into directories that logically reflect the website’s topic and focus. A poorly organized site, on the other hand, is usually difficult to navigate and harder to maintain.

## FILES AND DIRECTORIES

Before the introduction of Windows 95, a filename had to be short—no more than eight characters for the name part plus a three-character extension—if you wanted to work with that file on a Windows or IBM operating system. Programmers were comfortable using shorter filenames. They were faster to type and less prone to errors, even if they were more cryptic.

Today, there is no reason to abbreviate or shorten a filename. Because modern HTML editors and development systems keep track of a website’s files, you usually have to type in the name only the first time. A filename should be long enough to describe what the file is all about. This will make the robots happier, as well as any programmers who will work on the site in the future. On blogs, where no physical file for a web page exists, the blogging software is often configured to create permalinks for post entries by converting the post’s title to all lowercase letters and replacing blanks and special characters with dashes. It would not be surprising to find, for example, a URL such as this:

http://myblog.com/ten-ways-to-maximize-your-social-media-marketing/

Macintosh and Windows operating systems handle filenames with spaces and other special characters nicely. Web servers do not do so well with such characters. In URLs, such characters must be encoded. Avoid using any character in a filename other than uppercase and lowercase letters, digits, periods, dashes, and underscores. Besides using saner and more descriptive filenames, here are some other suggestions for keeping a site organized:

- Use all lowercase letters for filenames unless there is a specific reason not to. This will result in better sorting of file listings. Filenames on Windows-based servers are not case-sensitive. This means that a URL such as http://example.org/index.htm will correctly link to the file Index.HTM if it is on a Windows-based server. But the link will break if the website is moved to a UNIX server.

- Use consistent filename extensions. All the JPEG images on your site should have the extension .jpg or .jpeg. Pick one and use it for all your JPEG image files. Likewise, use either .html or .htm, but not both, for the HTML files. The same goes for .txt versus .text for text files.

- Use subdirectories to organize supporting files such as scripts, stylesheets, and media files. This not only helps keep the files organized as the site grows, but it also makes it easier to back up all your images, for example.

- Add version information to the end of a filename if you need to make temporary backup copies of specific files. That is, instead of naming the new version of about.html new_about.html, give it a name like about_new.html.

- Use a date stamp for backup copies of files. For example, use about_20100501.html instead of old_about.html or about.bkup.html. Using dates in a year-month-day format will keep them in proper order in date-sorted file listings.

## PAGE LAYOUT

On a typical website, most pages share a basic layout consisting of the following:

- A header area at the top of the page with the website’s name and logo image
- A content area, possibly organized into sections and divisions
- Sidebars with navigation, advertisements, and other special content
- A footer area with address, copyright, and other auxiliary information

The HTML5 specification, in recognizing this as a de facto layout, provides section, header, and footer elements.

Your web pages don’t have to follow anyone else’s layout. One of my favorite early web pages was a student’s project that illustrated the solar system with images of the planets on a black background. The images were scaled proportionally to show their relative sizes and were presented in reverse order from Pluto to Mercury. Each image was in a table cell, with the height of the cell proportional to that planet’s distance from the sun.² Paging down to the sun (a thick yellow line at the bottom of the page) gave you a true impression of our solar system's size. If printed, the page would have consumed a few thousand sheets of paper! A student today might do a similar project based on the HTML5 canvas element. Imagine swinging your way around the solar system on an iPad or other touch-sensitive computer.

A web page is more than what appears on its surface. It has three-dimensional aspects. Content can be hidden and made to appear using scripting elements and can be layered using CSS positioning. Best of all, a web page can be an interactive platform for deploying widgets and other fun things.

As soon as the basic file structure of a new website is in place, the next step is deciding what should stay the same on every page and what will change. If the website will have different types of pages, you must ask the same question of each page type. A more commonly structured web page with header, footer, and sidebars can have much of that page content coded once and included in each page as it is built.

There are two ways to include common content and markup in web pages: using an offline development environment and using server-side includes. A good development environment uses an HTML editing application with macro functions and defined templates. Pages are edited on a local computer, and authors insert special include tags or commands into the page. These are filled in by the editing program when it publishes the page to the website. Server-side includes are a means of instructing the web server, using commands embedded in the file in the form of special HTML comments, to include other material in the web page before sending it back to the requesting browser. For example:

```html
<div id="logo-head">
<!--#include file="logohead.html"-->
</div>
```

The advantage of server-side includes is that if a change is required in one of the common elements, such as adding a new item to the main menu, only the one include file has to be changed. With a client-side development approach, all pages using that template must be republished to the site. However, pre-processing files containing server-side includes uses extra resources on the server. Therefore, many web hosting companies enable this feature only for files that have the special extension .shtml. The use of server-side includes is not as common today as it once was because of the popularity of PHP applications that can do everything server-side includes can do and a lot more. Many web hosting companies enable PHP by default. Check the support pages of your web hosting company, or run a quick test, before deciding to use server-side includes or some other server-side technology.

Often a section of included code is exactly the same on a number of website pages except for just one tiny detail. An example is a main menu with a requirement to highlight the link corresponding to the current page. There is no reason to despair. You can use JavaScript or jQuery after the page loads to fix things.

Let's say you have a menu with three items defined in an unordered list:

```html
<ul id="nav">
<li><a href="index.shtml">Home</a></li>
<li><a href="about.shtml">About</a></li>
<li><a href="contact.shtml">Contact</a></li>
</ul>
```

This navigation list is included in every page on your site. You need a way to compare the location of the current page to the values of the href attributes in the list of links. The following two statements create a JavaScript variable, this_page, containing the filename of the current page:

```javascript
last_slash = location.pathname.lastIndexOf('/');
this_page = location.pathname.substr(++last_slash);
```

The first statement finds the location of the last slash in the current page's URL. The second statement extracts from the URL the substring following that last slash. Now you need a jQuery expression that finds the appropriate link in the menu and does something with it. Here is such an expression:

```javascript
$(document).ready(function() {
var s = "nav a[href='" + this_page + "']";
$(s).addClass("thispage");
});
```

Briefly, this expression calls an anonymous function when the document is ready and the DOM is fully defined. The function selects the anchor element

3. To extract the filename without the slash, one must be added to the index of the last slash. This is done with the increment operator (++), because the plus operator (+) in JavaScript means string concatenation. In other words, 2 + 2 = 22 in JavaScript, not 4. This annoying dual use of the plus symbol is the source of many JavaScript bugs.
