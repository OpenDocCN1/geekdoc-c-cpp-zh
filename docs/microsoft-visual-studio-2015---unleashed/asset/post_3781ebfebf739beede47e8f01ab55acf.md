
```
ModelState.AddModelError ("",
response.ReasonPhrase);
}
}
}
return View(customer);
}
```

We can now run the application. Again, make sure the Web API services application is running. You can click on a customer Edit link in the customer list (see Figure 19.14). This brings up the page shown in Figure 19.15. Clicking the Save button posts the page back to the controller, off to the service, and returns the customer list view with the updated change.

## Use jQuery to Create a New Customer

The jQuery library is a JavaScript library that makes the business of using JavaScript to write AJAX calls much easier. It is a framework that wraps some repetitive, complex JavaScript for client-side programming. jQuery is included with all Visual Studio web templates. (For more details on jQuery, see jQuery.com and our discussion in Chapter 18.)

jQuery is especially useful because it contains helper methods that allow you to make HTTP GET and POST requests. These methods are part of the jQuery AJAX capabilities. The following are key methods here:

- jQuery.get() sends a GET request to a server and manages the results.
- jQuery.post() sends data via a POST to a server and handles the response.
- jQuery.getJSON() sends a GET request and processes the results as JSON-encoded data.
- jQuery.ajax() is the low-level method for performing asynchronous HTTP requests. Note that the methods just listed are shorthand methods that can be used in place of jQuery.ajax(). However, the ajax method can also be used for GET and POST requests. Its biggest benefit is that it can be used when sending requests using the HTTP verbs PUT and DELETE (for which there are no shorthand methods).

Notice that each of these methods is prefixed by a call to the jQuery object. The shorthand for this call is a dollar sign ($), as in $.post. The post method takes a URL to the service, data that is to be sent to the service, and a callback function that is executed when the request completes. The following outlines using the $.post method to call the Web API service to save a newly created customer:

- 1. Using the WebApiClient project, open the Create.cshtml page (created earlier) and remove the template content from the page.
- 2. Add a model definition for Customer at the top of the page as we did with the Edit page. This will make it easier to write the markup and validation for the form. The following shows an example.

Click here to view code image

```
@model WebApiClient.Models.Customer
```

- 3. Define the HTML form tag to nest the input controls. The following shows an example. In this case, we set the ID of the form so we can select it using jQuery. The action and the method are set. However, we are not going to write corresponding logic in the controller. Instead, we will intercept the post using our jQuery call.

```
<form id="form-create" action="create"
method="post">
```

- 4. The rest of the view should be similar to the Edit view created earlier. This is again just standard HTML/Razor syntax for each property of Customer.

Note: this markup is also lengthy and thus omitted here. Please check the source code download for the book to examine this view more closely. You can also jump ahead to Figure 19.16 to see the view in action.

- 5. Write the JavaScript that will call the service (POST to /api/customer) using jQuery. We will add the script to the bottom of the Create.cshtml file.

For starters, mark the script section using the @section Scripts identifier. This tells ASP.NET that your script should be loaded in the Scripts section of the page. Recall that the _Layout.cshtml page in Views/Shared defines when and where page sections are rendered.

Listing 19.12 shows an example of the section, the inclusion of the validation libraries for the form, and the newly created JavaScript code to call the service. (We will walk through this code in a moment.)

## LISTING 19.12 The jQuery Code to Call the Web API Post (customer) Method

Click here to view code image

```
@section Scripts {
<script src="@Url.Content("~/lib/jquery-validation/jquery.validate.js")">
</script>
<script src="@Url.Content("~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js")">
</script>

<script type="text/javascript">
var url = "http://localhost:xxxxx/api/customer";
$('#form-create').submit(function () {
//Clear result message.
$('#result').html("");
//Verify form is valid.
if ($('#form-create').valid()) {
  //Serialize the form data and post to the web service.
  $.post(url, $('#form-create').serialize())
    .success(function () {
      window.location = "/customer";
    })
    .error(function () {
      $('#result').html("Error saving customer.");
      return false;
    });
  });
});
</script>
}
```

The JavaScript starts by defining the variable, url, that points to our service method (note you need to include your port number instead of xxxxx). Next, notice that the code is set to run when the form posts, $('#form-create').submit. This uses the jQuery to find the form and attach a method to the submit event.
Inside the form submit function, we use the jQuery $.post to call our web service. We pass in the URL and the form as serialized, $.post(url, $('#form-create').serialize()).
Upon success, we navigate back to the customer list page. If there is an error, we add a message to the top of the form using the jQuery selector call $('#result').html. (See the HTML for the page.)

- 6. Add a method to the CustomerController class to return the page, as in the following.

```
public IActionResult Create()
{
    return View();
}
```

You can now run the page and create new customers. Make sure to run the Web API services project first. Navigate your browser to /customer to see a list of customers. Click the Create New link (refer to Figure 19.14). This should bring up the form shown in Figure 19.16. Notice that the validation works without a post to the service. Enter valid form data and click Save. Your new record will be added to the collection associated with the Web API service.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_966_0.png)

FIGURE 19.16 The Create New Customer page uses jQuery to call the Web API service to save a new customer.

## Use jQuery to Delete a Customer

The last Web API client example is a call to the `Delete(id)` service (refer to Listing 19.7). Again, we have the choice of making this call from the client app’s controller on the server using `HttpClient` or directly from the user’s web browser using jQuery and AJAX. For this example, we will demonstrate the latter. The following walks you through a few simple steps (assuming you have completed the prior tasks in this section).

- 1. Using the `WebApiClient` project, open the `Index.cshtml` page (created earlier to show a list of customers in a table).

- 2. Add markup at the top of the page as a container that displays an error if the web service delete call fails.

```
<div id="result" class="text-danger"></div>
```

- 3. Add an identifier for each table row. This will allow the row to be selected using jQuery and removed on a successful delete. The following shows the addition to the row definition inside the `foreach` loop.

```
<tr id="row-@item.Id">
```

- 4. Remove the `ActionLink` for Delete in the column at the bottom of the table row definition. Replace this with a standard anchor tag that calls a new JavaScript function you will write, deleteCustomer(id). The following shows an example.

```
<a href="javascript:deleteCustomer(@item.Id)">Delete</a>
```

- 5. The last step is to write the JavaScript function and call the jQuery $.ajax function. Listing 19.13 shows an example. Notice that we set the $.ajax call type to DELETE to send the HTTP DELETE verb request. Notice too that the URL is simply a call to /api/customer/id (note you need to include your port number instead of xxxxx). The Web API routes this call to the proper method by the HTTP verb used.

Finally, the results are processed in a function called when the call completes. If the status code is 204 (no content, we use a jQuery selector to find the row and remove it. Otherwise, we display an error to the user.

## LISTING 19.13 The jQuery Code to Call the Web API Delete(id) Method

```
@section Scripts {
<script type="text/javascript">
function deleteCustomer(id) {
    //Clear result message.
    $('#result').html("");

    //Send delete request to web service.
    $.ajax({
        url: "http://localhost:xxxxx/api/customer/" +
        id,
        type: 'DELETE',
        complete: function (response) {
            if (response.status == 204) {
                $('#row-' + id).remove();
            }
            $('#result').html("Error deleting customer.");
        }
    });
}
</script>
}
```

## WCF Service Applications

WCF services have become less prevalent because web developers prefer the more straightforward programming model of REST-based services (and the Web API). However, WCF still has its place for writing robust services that can be called by multiple clients using multiple endpoints/protocols.

Like web services, WCF services have their own set of terms. It is important
