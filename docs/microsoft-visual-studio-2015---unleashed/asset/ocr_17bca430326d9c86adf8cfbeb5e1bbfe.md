# Creating a Web Application with ASP.NET 5/MVC 6

The MVC design pattern is at the core of most of the ASP.NET templates. If you have worked with it in past editions, you find that it works in a similar way under Visual Studio 2015 and ASP.NET 5/MVC 6. In fact, some of the bigger changes (those surrounding the framework and project structure) have been discussed already. This section takes a look at the MVC pattern and illustrates creating websites using it with ASP.NET.

# Understanding the MVC Pattern

The ASP.NET MVC application template works to separate your code and markup into three distinct layers: the model represents your application domain objects (or data), the view is how you render data to the user and request their input, and the controller is where you write logic to handle user requests and combine model data with the right view when responding to users. Putting code into layers has been a good practice for many years. Layered separation increases opportunities for code reuse, makes your code more understandable, and supports test-driven development. The ASP.NET MVC framework requires this separation. Figure 17.16 shows an illustration of the ASP.NET MVC implementation.

![](bbox=[0.11, 0.41, 0.88, 0.585])

FIGURE 17.16 An ASP.NET MVC application abstracts the model (data) from the view (user interface markup) and the controller (code to connect the model and view).

# Note

If you are used to Web Form development, you will quickly notice that ASP.NET MVC does not use the ASP.NET Web Forms control model. Instead, it gives developers greater control of their HTML output using standard HTML <input/> and related tags. This ensures lightweight, simple markup that is easier to write, understand, and test.

The following provides additional details on the three layers that make up an ASP.NET MVC web application:

+   ▶ Model—A model represents the code that is used for managing the domain model (or data) of your application. A modern model is defined by simple classes that represent your domain objects and the Entity Framework for persisting those classes to, and retrieving them from, a