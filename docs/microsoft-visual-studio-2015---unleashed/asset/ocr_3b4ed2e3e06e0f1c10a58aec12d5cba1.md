# Note

The ASP.NET 5 Web Site template is based on MVC. MVC has its own pattern for calling a controller, getting model data, and associating that data with a view as part of the response (see Chapter 17). In this example, we are going to mix the MVC pattern with jQuery. We will show calling services from both the controller (using System.Net.Http) and directly from the client with jQuery AJAX calls.

You might prefer a cleaner approach that uses either all MVC controller calls or all jQuery client calls. You could, of course, also use standard HTML pages, Web Forms, or an SPA built on things like AngularJS (see Chapter 18).

# Use HttpClient to Call the Web API Service and Display a List of Customers

The first example will be to call an HTTP service from the server using MVC. Think of the server like you would a native device (Windows phone or tablet). In the case of a native device, you use a library that knows how to send HTTP requests and process the results. In this case, we will use Microsoft.Net.Http.

We are going to leverage the ASP.NET MVC pattern for this example. This means creating a Model to represent the Customer, a View to display the customers, and logic in the controller to handle the request (and call the Web API customer services). The following walks you through creating the Model, View, and Controller.

+   1. Add the Customer model class to the WebApiClient project. Open Solution Explorer, right-click the Models folder, and choose Add New Item. Select a Class template and name the class file Customer.cs. Remember, the web service is going to return a JSON message and not a strong type. We will use HttpClient to deserialize the JSON message into a collection of Customer instances.

+   2. Create a new definition of the Customer class to match the one defined by the service (or simply copy the definition from the WebApiSampleEmpty project; refer to Listing 19.1). Be sure to add a using statement for System.ComponentModel.DataAnnotations.

+   3. Define the view. Open the file Index.cshtml under the project folder Views/Customer (and delete the template contents). Add the model definition for the page to the top as in, @model IEnumerable<WebApiClient.Models.Customer>. Recall that this tells the page to expect a list of Customer instances as the model, set by the controller.

+   4. Add HTML markup and Razor syntax (or TagHelpers) that defines a table to hold the customer data. Listing 19.8 shows an example using Razor syntax (see Chapter 17 on how you could also use TagHelpers instead). Notice that the table body is enclosed by a for each loop to