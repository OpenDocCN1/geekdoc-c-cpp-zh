
## Host Objects

## Browsers and the DOM

In the previous chapter we studied the JavaScript programming language. Although the programs we developed were run by a web browser, they had relatively little interaction with either the browser itself or the document displayed by the browser. In this chapter we will focus our attention on the Document Object Model (DOM), an API (application programming interface) that defines how JavaScript programs can access and manipulate the HTML document currently displayed by a browser. (In Chapter 7, we’ll learn that the DOM can also be used by other programming languages, such as Java, to input and process XML documents.) In addition, we’ll learn how JavaScript programs can be informed of user interactions, such as mouse movements or clicks.

JavaScript programs access the DOM through a host object named document. Commonly used browsers also provide a number of other host objects. Unlike document, these objects are not covered by any formal standard. However, a de facto standard exists in that quite a few host objects are common to both IE6—by far the most popular browser at the time this was written—and Mozilla 1.4—a browser designed to conform closely with DOM standards. So, in addition to covering the document object, this chapter will also briefly cover a number of other common host objects. These objects provide services such as allowing a JavaScript program to navigate the browser to another URL or to resize the browser window.

### 5.1 Introduction to the Document Object Model

The JavaScript language itself, as we have learned, contains no facilities for interacting with a browser or with the document contained in the browser. Instead, such facilities are provided by the browser in the form of host objects that are stored as properties of the JavaScript global object, which is named window in IE6 and Mozilla 1.4 (and, as far as I know, in every other desktop browser). We learned in the previous chapter about two host objects that are commonly provided by browsers: alert and prompt. As noted in the opening paragraphs of this chapter, we will be focusing on another host object, which is normally stored in the document property of the JavaScript global object. The definition of the properties of this object, many of which are themselves objects with their own properties, is known as the Document Object Model (DOM).

As an introductory example, let’s see how the familiar rollover effect (an image changes when you place the mouse over it, and changes back when the mouse moves away from the image) can be produced using the DOM. Figure 5.1 shows an HTML document with an `<img>` element that includes two attributes, onmouseover and onmouseout, whose values are JavaScript function calls. These are examples of intrinsic event attributes, which

```
<!DOCTYPE html
PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html>
<head>
<title>Rollover.html</title>
<script type="text/javascript" src="rollover.js">
</script>
<meta http-equiv="Content-Script-Type" content="text/javascript" />
</head>
<body>
<p>
<img id="img1" src="CFP22.png" alt="flower pot"
height="86" width="44"
onmouseover="show('img1', 'CFP22.png');"
onmouseout="show('img1', 'CFP2.png');" />
</p>
</body>
</html>
```

FIGURE 5.1 HTML document with calls to JavaScript function.

we will learn more about later. For now, it's enough to note that the onmouseover attribute specifies JavaScript code that will be executed when the mouse cursor is placed over the img element, and the onmouseout attribute specifies code to be executed when the cursor subsequently moves away from the img. The code in both cases is a call to a function named show(). (The browser knows that this is JavaScript code because of the meta element earlier in the document, which is also discussed later.)

Intrinsic event attributes and the meta element are part of the HTML specification, so we haven't yet seen anything directly related to the DOM. But we will when we look at the JavaScript show() function (Figure 5.2). First, the function calls the getElementById() method of the document object, passing it the value of the first argument passed to it (which is the String img1 in both calls to show()). This method takes a String and returns a JavaScript Object that represents the document element having the specified String as its id attribute value. This object, in turn, has a method setAttribute() that allows JavaScript code to assign values to the attributes of an img element, such as the src attribute (Figure 5.3). So the show() function uses this method to assign the value of its second argument (a String representing a URL) to the src attribute of the img element. After this change is made, the browser causes a different image to be displayed for this img element.

```
// rollover.js
function show(eltId, URL) {
var elt = window.document.getElementById(eltId);
elt.setAttribute("src", URL);
return;
}
```

FIGURE 5.2 JavaScript function accessing the DOM.

![](img/c6d57da9075e1512a2e36abf96b9b0f2_267_0.png)

FIGURE 5.3 Each element in an HTML document has a corresponding Object (an instance of Element) that can be accessed using getElementById(). HTML attributes of an element can be specified using the setAttribute() method.

Putting this all together, we can see that the net effect is that the browser initially displays the image at relative URL CFP22.png. When the mouse moves over this image, the show() function is called with a second argument of CFP22.png, so the image is replaced with the one located at URL CFP22.png. When the mouse moves away, show() is again called, and the original image is restored.

Now that we've been introduced to the DOM, let's briefly look at some of its history.

### 5.2 DOM History and Levels

A relatively simple document object model was incorporated in the Netscape 2.0 browser so that JavaScript could interface with this browser. The model included a write() method, which could be used to dynamically add content to a document. It also provided access to form controls and anchor elements, so aspects of these controls and elements could be changed dynamically by a JavaScript program. However, many elements of the document displayed by the browser, including the document's images, could not be modified through this early model. The Netscape 3.0 browser's document object added the ability to modify images, enabling the rollover effect that we have just seen, which proved to be a popular feature. Internet Explorer 3.0 contained a similar document object model.

The 4.0 versions of the Netscape Navigator and Internet Explorer browsers opened up essentially the entire document along with style information to access from scripts, but the two browsers implemented their document object models in substantially different ways. In fact, these differences in document object models were in many ways more difficult for developers to handle than the differences in HTML between the browsers. The W3C responded quickly to these emerging differences, beginning formal work on developing a standard DOM in August of 1997 (Netscape 4.0 was released only a few months earlier, and the final release of IE 4.0 did not come until a few months later).

Taking the Netscape and IE 3.0 versions as a starting point (sometimes referred to as the DOM Level 0, although there is no official standard by that name), the W3C released its initial DOM recommendation in October of 1998 [W3C-DOM-1]. This is known as DOM Level 1 and consists of two modules: Core and HTML. The Core module specifies functionality designed to be used with any XML document, while the Level 1 HTML module specifies higher-level DOM access tailored to HTML documents. The Level 2 HTML module also contains Core and HTML modules along with several others, particularly Events and Style, that extend Level 1 functionality. Level 2 HTML is in some ways incompatible with Level 1 HTML and is viewed by the W3C as obsoleting it. Portions of a Level 3 DOM have become W3C recommendations, but browser support for this level is still evolving at the time of this writing, and for the most part the changes from Level 2 do not impact typical HTML document handling as much as they do more general XML document processing. Given this history and the support available in modern browsers and other software (such as the Sun™ Java API for XML Processing, JAXP) for DOM Level 2, I will focus in this chapter on this level.

One of the primary contributions of the W3C effort has been to generalize the DOM beyond its use solely as a means for a scripting language to access HTML documents within a browser. Instead, the DOM as defined by the W3C applies to arbitrary XML documents as well as to HTML, and the DOM is designed to be used by standalone applications written in languages such as Java in addition to being used by scripts running within browsers. This generality comes at the price of some additional complexity. In order to reduce this complexity somewhat, in this chapter I will only cover JavaScript access to the DOM of an HTML document contained within a browser. Java access to XML documents via the DOM will be explored in Chapter 7. Also, while there are actually six different W3C recommendations that collectively define DOM Level 2, I will only cover portions of four of them: DOM 2 Core [W3C-DOM-2-CORE], Events [W3C-DOM-2-EVENTS], Style [W3C-DOM-2-STYLE], and HTML [W3C-DOM-2-HTML]. Full details on DOM 2 can be found in the DOM section of the W3C web site: http://www.w3.org.

The next several sections will proceed as follows. First, we’ll look in more detail at the HTML intrinsic event attribute facility, which we’ve seen is often used in conjunction with JavaScript functions accessing the DOM. Next, we’ll see how DOM calls can be used to modify the style of elements in a document. These features are sufficient to do much of the DOM processing typically found in a JavaScript program. Then we’ll look at several more advanced topics that facilitate capabilities such as dropdown menus; some of these features will also be useful when we learn about DOM processing of XML documents. We’ll also explore some of the ways in which browsers deviate from the DOM recommendations, learn how to detect these deviations, and consider ways of dealing with them. Finally, I’ll briefly cover some other host objects that are commonly found in modern browsers.

### 5.3 Intrinsic Event Handling

For the most part, browser-based JavaScript programs are event-driven. That is, JavaScript functions are normally not called directly from the top level of a JavaScript program. Instead, functions are called in response to various user actions, such as clicking a button or moving
