
from the menu whose href attribute matches the filename stored in this_page and adds a class attribute to it with the value thispage. That new CSS class can be used to style the anchor element differently from the other links as required—to swap foreground and background colors, for example:

```
#nav a { color: blue; background-color: white; }
#nav a.thispage { color: white; background-color: blue; }
```

## NAVIGATION

Website navigation can consist of several elements. Most websites have some form of navigation menu—either a menu bar incorporated into the page's header or a list of links in a sidebar. Menu bars should always provide a link back to the website's home page. It is standard practice to link the website's title or logo image in a page's header area to the home page as well. A website with long pages should duplicate the main navigational menu in the footer areas of pages. Websites with many levels of organized content should provide navigation “breadcrumbs,” a horizontal list of links providing a path from the current page back to the website's home page.

eBay, the popular auction site, provides a good example of the use of breadcrumbs and other navigational aids. Figure 5.1 shows the top-left portion of an eBay page, which, along with the breadcrumbs, has menu bars and search boxes. eBay's website is, of course, a complicated affair powered by a huge database. Still, eBay has refined its site navigation over the years, and it exemplifies good practices.

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_238_0.png)

Figure 5.1: Navigation Items on an eBay page

Breadcrumbs are easy to create. The technique eBay uses is just a simple list of links, with the items displayed inline. The “arrows” separating the “crumbs” are the greater-than character (>) coded with the HTML character entity &gt;. Example 5.2 shows how to duplicate eBay’s breadcrumbs with HTML and CSS. Figure 5.2 shows how this appears in a browser.

### Example 5.2: HTML and CSS coding for breadcrumbs

```
<!DOCTYPE html>
<html>
<head>
<title>Example 5.2</title>
<style type="text/css">
ul.bcrumbs li { display: inline; font: large verdana,sans-serif; }
ul.bcrumbs li a { text-decoration: none; }
</style>
</head>
<body>
<ul class="bcrumbs">
<li><a href="">Home</a> &gt;</li>
<li><a href="buy/">Buy</a> &gt;</li>
<li><a href="buy/music/">Music</a> &gt;</li>
<li><a href="buy/music/cds/">CDs</a> &gt;</li>
<li><b>Search results</b></li>
</ul>
</body>
</html>
```

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_239_0.png)

Figure 5.2: Breadcrumbs show the way back home

Hypertext links embedded in the content of each page are as important as menus. Although menus are essential in getting visitors to a page with the information they want, links embedded in content allow the site visitors to explore a website in a more unstructured way. Embedded links allow the visitors to follow their own thoughts. Also, robots like embedded links because they add the context information to the current document.

Other forms of navigation can add to a website's usability. These include buttons, drop menus, tabs, and imagemaps. Buttons are useful for links leading to special pages or offerings. Drop menus are handy when you need to present a long list of linked items but don't want to take up too much page real estate. Tabs select sections of different content that occupy the same space. In that respect, tabs are not actually hyperlinks, but a mechanism to bring alternative content sections to the forefront. Imagemaps let you assign links to defined areas of a graphic. All these techniques require a little extra programming, but they are worth it.

## Buttons

The HTML button element creates a button. It is most commonly used as a control in forms, but with a little scripting, it can also be used to perform actions anywhere. Buttons can also be defined with the HTML input element when its type attribute is "button". But the input element is self-closing, whereas the button element is a container that allows content with HTML markup.

The button element does not have a default action, so to make it a link, an onclick attribute is needed. The value of the onclick attribute should be a JavaScript expression that sets, for example, the location of the current document. The following code creates a button that, when clicked, takes the visitor to the page about.html:

```
<button onclick="location='about.html';">More Info</button>
```

Example 5.3 defines three buttons. The first uses a variation of the preceding button code. The second button calls a JavaScript function, defined in the page's head section, to pick a random URL. The third button does nothing, because it has a disabled attribute set to "disabled". If that button were enabled, clicking it would close the active page.

### Example 5.3: Creating and assigning actions to buttons

```
<!DOCTYPE html>
<html>
<head>
<title>Example 5.3</title>
<script type="text/javascript">
/* Provide an array of destinations */
links = [ 'http://yahoo.com',
'http://google.com',
'http://bing.com' ];

/* simple function to link to a random URL */
function goToRandomURL() {
var x = Math.floor(links.length * (Math.random() % 1));
location = links[x];
return;
}
</script>
</head>
<body style="padding: 36px;">
<div style="text-align: center;">
<button id="btn1" onclick="location = this.value;"
value="about.html">More Info</button>

<button id="btn2" onclick="goToRandomURL();"
value="">Random Search Engine</button>

<button id="btn3" onclick="self.close();"
disabled="disabled" value="exit.html">Go Away!</button>
</div>
...
</body>
</html>
```

Figure 5.3 shows how the buttons are rendered in a typical browser.

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_242_0.png)

Figure 5.3: Three buttons using JavaScript onclick handler attributes

In Example 5.3, the first button is given an onclick attribute with the value location = this.value; and the URL is set in the value attribute. this is a special JavaScript variable that always refers to the document element in question. Putting the URL in an attribute separate from the JavaScript command in the onclick attribute makes it easier for other scripting components on the page to read and reset the URL. It also provides a little more information to robots, which are disinclined to scan event handlers and have distaste for JavaScript in general.

The Random Search Engine button works by calling the function goToRandomURL(), which uses JavaScript's built-in random-number generator to choose a link from the array of URLs defined just above the function's definition. Using a function in an event-handling attribute allows the same code to be called from anywhere. Although the math in this function looks a bit complicated, it is just an expression for converting the output of the random-number generator, a real number between 0 and 1, to an integer between 0 and the number of items in the array minus 1. (JavaScript arrays start with the index 0.)

The third button's onclick attribute contains an expression that closes the active window. self is another special JavaScript variable that refers to the current document window. To enable this “Go Away!” button, all that is needed is another button (or any element, for that matter) on the page with an event handler that sets the disabled status to false. The JavaScript expression for resetting the button is

```
getElementById('btn3').disabled = false;
```

Why use buttons at all for links if it is possible to use CSS to make an anchor element look and act just like a button? The answer is that a button element is generated by the operating system's graphical user interface (GUI) instead of by the browser. It has a built-in set of behaviors that simulate the effect of a physical button. In other words, clicking a button is a more definitive action than clicking a link. Also, buttons can be easily disabled and enabled in response to other page events, as shown by the third button in Figure 5.3.

One last thing about buttons. Like anchor elements, they can contain arbitrary content, including other markup. Unlike anchors, buttons have a defined appearance and behavior determined by the operating system. Depending on which desktop and browser themes the user is using, buttons can look much different than you expect. Therefore, even though any content and markup can be placed inside the button element, it is best not to have too much markup and too many CSS styles there. As with anchor elements, the markup inside a button should not contain any buttons, links, or other elements that respond to mouse or touch actions. The effects of such constructions are unpredictable and will confuse site visitors.

## Drop Menus

A drop menu reveals a choice of options when it is clicked. The options stay visible until the mouse or finger is moved outside that element. Drop menus can be created using hidden elements, as described in Example 3.20 in Chapter 3, “Elements of Style,” or by using a select element with an event handler, similar to how buttons can be made into links. Like buttons, select elements are rendered by the GUI of the visitor’s operating system. They are designed to provide a similar appearance and experience as other applications that run on that user’s computer. To use a select element as a menu of links, add an onchange attribute. For example:

```
<select onchange="location = this.options[this.selectedIndex].value;">
<option value="#">Go to the...</option>
<option value="about.html">About Page</option>
<option value="contact.html">Contact Page</option>
</select>
```

This code sets the value attribute of each option element to the destination URL corresponding to that choice. The default for a select element is to show the first option when it is not activated. In this code snippet, the first item serves as a label, and its value attribute is set to the current page. Otherwise, there would be no way to select that first item.

As an alternative to using a select element or CSS drop menu, jQuery provides a nice way to create a drop menu with a hidden element that appears when another element is clicked. Example 5.4 shows how to create a simple drop menu. It still needs CSS to make it look right (see the comments in the code), but using jQuery helps ensure that it will work on most browsers.
