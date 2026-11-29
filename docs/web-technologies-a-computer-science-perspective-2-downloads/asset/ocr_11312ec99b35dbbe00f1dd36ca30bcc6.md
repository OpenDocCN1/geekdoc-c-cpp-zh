![](bbox=[0.15, 0.09, 0.85, 0.38])

FIGURE 5.3 Each element in an HTML document has a corresponding Object (an instance of Element) that can be accessed using getElementById(). HTML attributes of an element can be specified using the setAttribute() method.

Putting this all together, we can see that the net effect is that the browser initially displays the image at relative URL CFP22.png. When the mouse moves over this image, the show() function is called with a second argument of CFP22.png, so the image is replaced with the one located at URL CFP22.png. When the mouse moves away, show() is again called, and the original image is restored.

Now that we've been introduced to the DOM, let's briefly look at some of its history.

# 5.2 DOM History and Levels

A relatively simple document object model was incorporated in the Netscape 2.0 browser so that JavaScript could interface with this browser. The model included a write() method, which could be used to dynamically add content to a document. It also provided access to form controls and anchor elements, so aspects of these controls and elements could be changed dynamically by a JavaScript program. However, many elements of the document displayed by the browser, including the document's images, could not be modified through this early model. The Netscape 3.0 browser's document object added the ability to modify images, enabling the rollover effect that we have just seen, which proved to be a popular feature. Internet Explorer 3.0 contained a similar document object model.

The 4.0 versions of the Netscape Navigator and Internet Explorer browsers opened up essentially the entire document along with style information to access from scripts, but the two browsers implemented their document object models in substantially different ways. In fact, these differences in document object models were in many ways more difficult for developers to handle than the differences in HTML between the browsers. The W3C responded quickly to these emerging differences, beginning formal work on developing a