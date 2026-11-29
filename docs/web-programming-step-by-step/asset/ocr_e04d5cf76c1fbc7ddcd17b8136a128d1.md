```
<h1>The Amazing Multiplier</h1>
<div>
<input type="text" size="3" /> * <input type="text" size="3" /> =<br />
<button>Compute!</button>
</div>
```

# The Amazing Multiplier

![](bbox=[0.07, 0.18, 0.2, 0.23])

# Example 8.14 Multiplier initial HTML code

To bring this page to life with JavaScript, we'll first need to link the page to a JavaScript file. This is done by adding a script reference to the page's header:

```
<script src="multiply.js" type="text/javascript"></script>
```

In the previous section about the DOM, we saw that JavaScript code can interact with elements on the page. Conceptually what we'd like to do is fetch the integers inside both text boxes, multiply them together, and display the result on the page. To do this, we'll need to access the DOM objects for both text boxes.

Earlier in this chapter we saw that you can access an HTML element's DOM object using the document.getElementById method. This means that in order to grab the integers to multiply, we'll need the two input elements to have id attributes. We will also need a place to display the answer on the page. Let's create an empty span with an id of answer and put the result into that span. Lastly, we want our JavaScript code to run when the Compute button is clicked, so let's add an onclick attribute that calls a JavaScript function named compute that we'll write in multiply.js.

```
<h1>The Amazing Multiplier</h1>
<div>
<input id="num1" type="text" size="3" /> *
<input id="num2" type="text" size="3" /> =
<span id="answer"></span><br />
<button onclick="compute();">Compute!</button>
</div>
```

# Example 8.15 Multiplier improved HTML code

Now that our HTML page is more JavaScript-friendly, let's write the compute function to be called when our button is clicked. We start by retrieving three elements by their ids: the two input boxes and the answer span. We can grab the text out of an input control by accessing its value property, which directly mirrors the value attribute in the HTML. Once we've multiplied the two numbers, we can store the result into the answer span by setting its innerHTML property. Example 8.16 shows the complete code and a screenshot of the appearance after the button is clicked.