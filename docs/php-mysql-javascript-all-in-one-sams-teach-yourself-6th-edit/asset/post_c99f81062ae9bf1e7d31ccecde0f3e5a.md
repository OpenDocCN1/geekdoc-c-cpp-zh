
**TIP**

The lines that set the `visibility` property might look a bit strange. The `?` and `:` characters create *conditional expressions*, a shorthand way of handling `if` statements. You'll learn more about these conditional expressions in Chapter 8, “JavaScript Fundamentals: Functions, Objects, and Flow Control.”

Figure 6.8 shows this example in action. In the figure, the first heading’s check box has been unchecked, so only the second heading is visible.

![](img/fd1a045802321d7c8ab685a617971216_180_0.png)

**FIGURE 6.8**
The text/hiding/showing example in action.

## Modifying Text Within a Page

You can also create a simple script to modify the contents of a heading within a web page (or any element, for that matter). As you learned earlier in this chapter, the `nodeValue` property of a text node contains its actual text, and the text node for a heading is a child of that heading. Thus, the syntax to change the text of a heading with the identifier `heading1` would be

```
var heading1 = document.getElementById("heading1");
heading1.firstChild.nodeValue = 'New Text Here';
```

This assigns the heading's object to the variable called heading1. The firstChild property returns the text node that is the only child of the heading, and its nodeValue property contains the heading text.

Using this technique, it's easy to create a page that allows the heading to be changed dynamically. Listing 6.8 shows the complete HTML document for a script that does just that.

### LISTING 6.8 The Complete Text-Modifying Example

```
<!DOCTYPE html>

<html lang="en">
<head>
<title>Dynamic Text in JavaScript</title>
<script type="text/javascript">
function changeTitle() {
if (!document.getElementById) return;
var newtitle = document.changeform.newtitle.value;
var heading1 = document.getElementById("heading1");
heading1.firstChild.nodeValue=newtitle;
}
</script>
</head>
<body>
<h1 id="heading1">Dynamic Text in JavaScript</h1>
<p>Using the W3C DOM, you can dynamically change the
heading at the top of this page..</p>
<p>Enter a new title and click the Change! button.</p>
<form name="changeform">
<input type="text" name="newtitle" size="40" />
<button type="button" onclick="changeTitle();">Change!</button>
</form>
</body>
</html>
```

This example defines a form that enables the user to enter a new heading for the page. Clicking the button calls the changeTitle() function, defined in the <script> tag in the <head> element. This JavaScript function gets the value the user entered in the form, and it changes the heading's value to the new text by assigning the value of the input to the heading1.firstChild.nodeValue property.

Figure 6.9 shows this page in action after a new title has been entered and the Change! button has been clicked.

![](img/fd1a045802321d7c8ab685a617971216_182_0.png)

**FIGURE 6.9**
The heading-modification example in action.

## Adding Text to a Page

You can create a script that actually adds text to a page rather than just changing existing text. To do this, you must first create a new text node. This statement creates a new text node with the text “this is a test”:

```
var node=document.createTextNode("this is a test");
```

Next, you can add this node into the document. To do this, you use the appendChild method. The text can be added to any element that can contain text, but in this example we will just use a paragraph. The following statement adds the text node defined previously to the paragraph with the identifier paragraph1:

```
document.getElementById("paragraph1").appendChild(node);
```

Listing 6.9 shows the HTML document for a complete example that uses this technique, using a form to allow the user to specify text to add to the page.

### LISTING 6.9 Adding Text to a Page

```
<!DOCTYPE html>

<html lang="en">
<head>
<title>Adding Text to a Page</title>
<script type="text/javascript">
function addText() {
if (!document.getElementById) return;
var sentence=document.changeform.sentence.value;
var node=document.createTextNode(" " + sentence);
document.getElementById("paragraph1").appendChild(node);
document.changeform.sentence.value="";
}
</script>
</head>
<body>
<h1 id="heading1">Create Your Own Content</h1>
<p id="paragraph1">Using the W3C DOM, you can dynamically add
sentences to this paragraph.</p>
<p>Type a sentence and click the Add! button.</p>
<form name="changeform">
<input type="text" name="sentence" size="65" />
<button type="button" onclick="addText();">Add!</button>
</form>
</body>
</html>
```

In this example, the <p> element with the ID of paragraph1 is the paragraph that will hold the added text. The <form> element is a form with a text field called sentence and an Add! button that calls the addText() function when clicked. This JavaScript function is defined in the <script> tag in the head element. The addText() function first assigns text typed in the text field to the sentence variable. Next, the script creates a new text node containing the value of the sentence variable and then appends the new text node to the paragraph.

Load this document into a browser to test it, and try adding several sentences by typing them and clicking the Add! button. Figure 6.10 shows this document after several sentences have been added to the paragraph.

## Create Your Own Content

Using the W3C DOM, you can dynamically add sentences to this paragraph. Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer fringilla nate sit amet est accumsan lacinia. Curabitur vitae eleifend metus, a imperdiet lorem. Fusce varius vulputate lacus eget venenatis. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Proin quis fermentum nulla, in mattis diam. Aliquam gravida nec magna at gravida. Quisque ac lorem quam. Duis ultrices dignissim auctor.

Type a sentence and click the Add! button.

**FIGURE 6.10** The text-addition example in action.

## Changing Images Based on User Interaction

Chapter 4 introduced you to the concept of user interaction events and their event handlers, such as the onclick event handler when a click action is made by the user. In that chapter, you invoked changes in a window display based on user interaction; in this section, you'll see an example of a visible type of interaction that is both practical and dynamic.

Figure 6.11 shows a page that contains one large image with some text next to it, and three small images farther down the page. If you look closely at the list of small images, you might notice that the first small image is, in fact, a smaller version of the large image that is displayed. This is a common display type for a small gallery, such as one you might see in an online catalog where an item has a description and a few alternative views of the product. Although close-up images of the details of products are important to the potential buyer, using several large images on a page becomes unwieldy from both a display and bandwidth point of view, so this type of gallery view is a popular way to display alternative images. I don't personally have products to sell, but I do have pictures of big trees that I can use as an example, as you can see in the figure.

### Swapping Images

![](img/fd1a045802321d7c8ab685a617971216_185_0.png)

Mariposa Grove is a sequoia grove located near Wawona, California, United States, in the southernmost part of Yosemite National Park. It is the largest grove of Giant Sequoias in the park, with several hundred mature examples of the tree. Two of its trees are among the 25 largest trees in the world by volume. The Mariposa Grove was first visited by non-natives in 1857 when Galen Clark and Milton Mann found it. They named the grove after Mariposa County, California, where the grove is located. The Giant Sequoia named the Grizzly Giant is between 1900–2400 years old, making it the oldest tree in the Mariposa Grove. In 1864, during the Civil War, U.S. Congress passed Yosemite Grant bill, which was signed by President Abraham Lincoln on June 30. The legislation designated Yosemite Valley and the Mariposa Grove. Yosemite Valley and the Mariposa Grove were ceded to California as a state park, and a board of commissioners was proclaimed two years later. Galen Clark was commissioned by the state as the Guardian of Yosemite. A campaign for federal control of the park was led by the Century magazine editor Robert Underwood Johnson, and by the landscape architect Frederick Law Olmsted. The Mariposa Grove Museum, the small building shown in the first plane, is listed on the National Register of Historic Places. Two Fallen Wawona Tunnel Tree, photo by the author

**FIGURE 6.11** An informational page with a main image and alternative images ready to click and view.

The large image on the page is called using the following img tag:

```html
<img
id="large_photo"
style="border: 1px solid black; margin-right: 11px;"
src="mariposa_large_1.jpg"
alt="large photo">
```

The style, src, and alt attributes should all make sense to you at this stage of the game. Additionally, as you can see, this image is given an ID of large_photo. Therefore, this image exists in the DOM as document.images['large_photo']—images are referred to by their ID. This is important because a bit of JavaScript functionality enables us to dynamically change the value of document.images['large_image'].src, which is the source (src) of the image.

The following code snippet creates the third small image in the group of three images shown at the bottom of Figure 6.11. The onclick event indicates that when the user clicks on this small image, the value of document.images['large_image'].src—the large image slot—is filled with the path to a matching large image.
