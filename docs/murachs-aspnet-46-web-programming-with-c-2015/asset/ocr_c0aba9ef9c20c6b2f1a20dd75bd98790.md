# The MVC design pattern

![](bbox=[0.15, 0.1, 0.82, 0.33])

# The MVC Components

+   - The Model-View-Controller (MVC) design pattern breaks web applications into their component parts so they are easier to code, test, and maintain.
+   - The model consists of the files that contain data access code, business logic code, and data validation code.
+   - The view consists of the files that create the HTML for the user interface and return a response to the user.
+   - The controller consists of the files that receive requests from the user, get the appropriate data from the model, and provide that data to the view.
+   - The view model is an optional component that consists of files whose only job is to transfer data from the controller to the view. Technically, this isn't part of the MVC pattern, but view models are often used with ASP.NET MVC.

# The benefits of MVC

+   - The MVC structure leads to better separation of concerns. For instance, the designers can work with the views and the developers can work with the controllers.
+   - Even if you are both designer and developer, with MVC you can more easily make changes. For example, if you change your data store from SQL Server to Oracle, you only have to change the model.
+   - The MVC structure can be more complex, because everything is broken into pieces. But if you follow specific conventions regarding what to name the pieces and where to put them, MVC frameworks will hook everything up for you. This means less code to write, and fewer configuration files to edit.
+   - The HTML produced by MVC frameworks is concise, which makes it easier to integrate with JavaScript libraries and can also improve page load performance.
+   - MVC works with the stateless nature of the web, so there's less overhead trying to replicate state. This can also improve performance.