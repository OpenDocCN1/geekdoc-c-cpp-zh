# # How to work with controls and postbacks

Now you know how to send data from a controller to a view, and how to work with the data once it gets to the view. But the simple views you’ve seen so far only display data. In a real world MVC application, you also need to interact with users through controls on a form, and you need to be able to work with the form data once the page is posted to the server.

# ## How to work with controls

In a Web Forms application, you use server controls to interact with users. But server controls aren’t available in ASP.NET MVC. Instead, you can use HTML and Razor to add input or select fields. Or, you can use some of the MVC HTML helpers that are summarized in the table in figure 25-12. These helpers are similar to server controls. Each of the helpers has several overloaded methods, and most have a second For version. The HTML For helpers are used with model binding and you’ll see how they work later.

To see how to use both HTML with Razor and the MVC HTML helpers, you can review the examples shown here. Note that these examples are from the view that produces the Order page you saw in figure 25-2.

The first two examples show how to add a form element with a drop-down list to a page. If you want the values entered in an HTML element to post back to the server, you need to place that element inside a form. But unlike Web Forms, with MVC you can have more than one form element on a page. For example, the view for the Order page has two forms. The first one, shown here, posts to the Index action method of the Order controller when a product is selected from the drop-down list. The second one, not shown here, posts to the List action method of the Cart controller when the Add to Cart button is clicked.

As you can see, the first example uses a traditional form element. Note, though, that the action attribute is a friendly URL that contains the name of the controller and action method to post to. The second example, by contrast, uses the Html.BeginForm helper method. The first two parameters in this method are the controller name and the action method name. The third parameter is the post method, and the fourth is an optional object that contains HTML attributes like id or class. Note that either way, you don’t include the “Controller” part of the controller’s name.

The first two examples also show how to create the products drop-down list. To do this using HTML, you code a select element and use Razor syntax to create the list items inside a foreach loop. To do this with an HTML helper method, you pass the id of the select element, the collection of items to display, and another optional HTML attributes collection.

The last two examples show how to create the quantity text box and product id hidden field. If you followed the code in the first two examples, you should be able to follow this code.