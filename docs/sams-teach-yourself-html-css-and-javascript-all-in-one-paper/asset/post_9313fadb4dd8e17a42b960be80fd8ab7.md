
## LISTING 21.3 Continued

```
img = (target ? target : e.srcElement;
// find the checkbox by removing "img" from the image ID
checkbox = document.getElementById(checkid);
checkbox.checked = !checkbox.checked;
// "click" the checkbox
checkbox.click();
// display the right image for the clicked or unclicked state
if (checkbox.checked) file = "checked.gif";
else file="unchecked.gif";
img.src=file;
}
//replace the second checkbox with a graphic
graphicBox("check2");
```

This script has three main components:

- The graphicBox() function converts a regular check box to a graphic one. It starts by hiding the existing check box by changing its style.visibility property, and then creates a new image node containing the unchecked.gif graphic and inserts it into the DOM next to the original check box. It gives the image an id attribute containing the text img plus the check box's id attribute to make it easier to find the check box later.
- The Toggle() function is specified by graphicBox() as the event handler for the new image's onclick event. This function removes img from the image's id attribute to find the id of the real check box. It executes the click() method on the check box, toggling its value. Finally, it changes the image to unchecked.gif or checked.gif depending on the state of the real check box.
- The last line of the script file runs the graphicBox() function to replace the second check box with the id attribute check2.

Using this technique has three important advantages. First, it's an unobtrusive script. The HTML has been kept simple, and browsers that don't support JavaScript will display the ordinary check box. Second, because the real check box is still on the page but hidden, it will work correctly when the form is submitted to a server-side script. Last but not least, you can use it to create any number of graphic check boxes simply by defining regular ones in the HTML file and adding a call to graphicBox() to transform each one.

To try this example, save the JavaScript file as checkbox.js and be sure the HTML file is in the same folder. You'll also need two graphics the same size, unchecked.gif and checked.gif, in the same folder.

## Summary

In this chapter, you've learned many guidelines for creating scripts that work in as many browsers as possible and how to avoid errors and headaches when working with different browsers. Most importantly, you learned how you can use JavaScript while keeping your pages small, efficient, and valid with web standards.

## Q&A

**Q.** Is it possible to create 100% unobtrusive JavaScript that can enhance a page without causing any trouble for anyone?

**A.** Not quite. For example, the unobtrusive script in the Try It Yourself section of this chapter is close—it will work in the latest browsers, and the regular check box will display and work fine in even ancient browsers. However, it can still fail if someone with a modern browser has images turned off. The script will hide the check box because JavaScript is supported, but the image won't be there. This is a rare circumstance, but it's an example of how any feature you add can potentially cause a problem for some small percentage of your users.

**Q.** Can I detect the user's email address using the navigator object or another technique?

**A.** No, there is no reliable way to detect users' email addresses using JavaScript. (If there were, you would get hundreds of advertisements in your mailbox every day from companies that detected your address as you browsed their pages.) You can use a signed script to obtain the user's email address, but this requires the user's permission and only works in some versions of Netscape.

## Workshop

The workshop contains quiz questions and exercises to help you solidify your understanding of the material covered. Try to answer all questions before looking at the “Answers” section that follows.

## Quiz

- 1. Which of the following is the best place to put JavaScript code?
  - a. Right in the HTML document
  - b. In a separate JavaScript file
  - c. In a CSS file

- 2. Which of the following is something you can’t do with JavaScript?
  - a. Send browsers that don’t support a feature to a different page
  - b. Send users of Internet Explorer to a different page
  - c. Send users of non-JavaScript browsers to a different page

- 3. Which of the following is the best way to define an event handler that works in all modern browsers?
  - a. `<body onload="MyFunction()">`
  - b. `window.onload=MyFunction;`
  - c. `window.attachEvent( 'load', MyFunction,false);`

## Answers

- 1. b. The best place for JavaScript is in a separate JavaScript file.
- 2. c. You can't use JavaScript to send users of non-JavaScript browsers to a different page because the script won't be executed at all.
- 3. b. The code window.onload=MyFunction; defines an event handler in all modern browsers. This is better than using an inline event handler as in (a) because it keeps JavaScript out of the HTML document. Option (c) uses the W3C's standard method, but does not work in Internet Explorer.

## Exercises

> Add several check boxes to the HTML document in Listing 21.2 and add the corresponding function calls to the script in Listing 21.3 to replace all of them with graphic check boxes.
> Modify the script in Listing 21.3 to convert all check boxes with a class value of graphic into graphic check boxes. You can use getElementsByTagName() and then check each item for the right className property.

## CHAPTER 22
## Using Third-Party Libraries

- WHAT YOU'LL LEARN IN THIS CHAPTER:
  - Why you might use a third-party JavaScript library
  - How to download and use one of the more popular third-party JavaScript libraries in your applications

Third-party JavaScript libraries, or code libraries written and maintained by another party for easy implementation in your own code, offer many advantages. First and foremost, using these libraries enables you to avoid reinventing the wheel for common tasks. Additionally, these libraries enable you to implement cross-browser scripting and sophisticated user interface elements without first having to become an expert in JavaScript.

### Using Third-Party Libraries

When you use JavaScript's built-in Math and Date functions, JavaScript does most of the work—you don't have to figure out how to convert dates between formats or calculate a cosine. Third-party libraries are not included with JavaScript, but they serve a similar purpose: enabling you to do complicated things with only a small amount of code.

Using one of these libraries is usually as simple as copying one or more files to your site and including a `<script>` tag in your document to load the library. Several popular JavaScript libraries are discussed in the following sections.

### Prototype

Prototype, created by Sam Stephenson, is a JavaScript library that simplifies tasks such as working with DOM objects, dealing with data in forms, and remote scripting (AJAX). By including a single prototype.js file in your document, you have access to many improvements to basic JavaScript.

For example, you've used the `document.getElementById` method to obtain the DOM object for an element within a web page. Prototype includes an

> **NOTE**
> Prototype is free, open-source software. You can download it from its official website at http://www.prototypejs.org/. Prototype is also built into the Ruby on Rails framework for server-side language Ruby—see http://www.rubyonrails.com/ for more information.

> **NOTE**
> jQuery's home page is at http://jquery.com/, where you can not only download the latest version, but also gain access to extensive documentation and example code. The companion UI library can be found at http://jqueryui.com/.

> **TIP**
> If you don't want to download and store the jQuery library on your own computer, you can use a remotely hosted version, such as the one by Google. Instead of including a locally hosted js file in your page head, use the following code:
>
> `<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.6.2/jquery.min.js" type="text/javascript"></script>`
>
> In many cases, this provides better performance than hosting your own version, due to Google's servers being optimized for low-latency, massively parallel content delivery.

improved version of this in the $() function. Not only is it easier to type, but it is also more sophisticated than the built-in function and supports multiple objects.

Adding Prototype to your pages requires only one file, prototype.js, and one <script> tag:

`<script type="text/javascript" src="prototype.js"></script>`

### jQuery

The first implementation of jQuery was introduced in 2006. What was originally an easy, cross-browser means DOM manipulation has subsequently become a stable, powerful library containing not just DOM manipulation tools, but many additional features that make cross-browser JavaScript coding much more straightforward and productive.

The library is currently up to version 1.6.2 and now also has an additional advanced user interface extensions library that can be used alongside the existing library to rapidly build and deploy rich user interfaces or add a variety of attractive effects to existing components.

Like the Prototype library described previously, jQuery has at its heart a sophisticated, cross-browser method for selection of page elements. The selectors used to obtain elements are based on a combination of simple CSS-like selector styles, so with the CSS techniques you learned in Part III, “Advanced Web Page Design with CSS,” you should have no problem getting up to speed with jQuery. For example, if you want to get an element that has an ID of someElement, all you do is use the following:

```
$("#someElement")
```

Or to return a collection of elements that have the someClass class name, you can simply use the following:

```
$(".someClass")
```

We can very simply get or set values associated with our selected elements. Let’s suppose, for example, that we want to hide all elements having the class name hideMe. We can do that, in a fully cross-browser manner, in just one line of code:

```
$(".hideMe").hide();
```
