# An introduction to MVC

Web Forms applications often combine code that accesses databases with HTML code, as with SqlDataSource controls. Also, the code-behind files in Web Forms applications are tightly coupled with their aspx files, which makes it hard for one person to work on an aspx file while another works on its code-behind file. Shortcomings like that can make it difficult to code, test, debug, and maintain large applications. That's why the developers of large web sites commonly use the MVC (Model-View-Controller) design pattern.

# The MVC design pattern

The MVC pattern works by breaking an application into component parts. Figure 24-1 presents a diagram that shows the components of the MVC pattern and how they work together.

The model is in charge of data. Specifically, it gets and updates the data in a data store. It applies business rules to the data. And it validates data entered by the user.

The view is in charge of the user interface. Specifically, it creates the HTML that the application will send to the browser in response to the browser's HTTP request.

The controller is in charge of coordinating the model and the view. Specifically, it receives the HTTP request from the browser, decides what data to get from the model, and then sends the data from the model to the appropriate view.

The view model is an optional component in charge of transferring the data retrieved by the controller to the view. View models usually consist only of properties, like the ones in data transfer objects. Although view models aren't required, they are widely used in ASP.NET MVC applications because they facilitate some of the data binding.

It's important to note that each component should stick to its own area of concern and be as independent as possible. For example, the model should retrieve and validate data but it shouldn't have anything to do with displaying it. Similarly, the controller should move data between the model and the view but it shouldn't apply any business rules to it. Setting up the components this way makes them more testable, and it makes it easier to change a component without affecting other components.

This figure also lists the main benefits of the MVC design pattern. In brief, breaking an application into separate parts makes it easier to have different team members work on different parts, to swap out parts, and to test individual components. MVC also produces applications that work better with the stateless HTTP protocol.