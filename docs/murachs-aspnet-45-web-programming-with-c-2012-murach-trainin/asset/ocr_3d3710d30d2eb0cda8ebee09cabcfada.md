# How to create a view

A view contains the HTML and Razor code that creates the user interface for the page. Figure 24-8 shows the expanded Views folder for the Shopping Cart MVC application and the process for adding a new view to it. Every action method in a controller that calls the View method needs to have a corresponding view.

The MVC framework expects a view to be in a folder with the same name as the first part of the controller that the view is associated with. It should also have the same name as the action method it is associated with. So, a view for the Index action of the HomeController should be called Index.cshtml, and it should be in the Home folder. If you follow these conventions, your views will be hooked up to your controllers without any further effort.

In the Views folder in this figure, you can see that the Home folder contains files called Contact.cshtml and Index.cshtml. These correspond to the Contact and Index action methods of the HomeController that you saw in the last figure. Although there are several ways to add views to the Views folder, the easiest way to make sure your views follow the proper conventions is to use the procedure in this figure. This procedure was used to add the Cart, Home, and Order folders to the application.

In contrast, the Shared folder, _ViewStart.cshtml file, and Web.config file were added by default when the application was created. You'll learn more about working with the _ViewStart view and the contents of the Shared folder later. The Web.config file contains configuration information related to the MVC framework, and you probably won't need to edit it.

When you create a view, you can create a regular view or a strongly-typed view. Strongly-typed views let you take advantage of IntelliSense when working with data sent from the controller, and you'll learn more about them in a minute.

You can also choose a scaffold template or create a partial view. Although neither of these options is covered in this chapter, you might want to experiment with them, particularly the scaffolding options.