To use the module, it needs to then be required inside the another JS file (or from within the Node REPL). This is done using the require() method. This takes the file that contains the module as an argument and returns the function that was exported:

```
const square = require('./squareFunction');
```

The function that was exported in the module is now assigned to the variable square, which is then used to call the function in the usual way:

```
square(6);
<- 36
```

# MVC Frameworks

Model-View-Controller (MVC) is a design pattern that's been used for a long time in server-side languages. It's a common way of designing software, and used by server-side frameworks such as Ruby On Rails and Django. In recent years it has been used in JavaScript code to make it easier to organize large-scale web applications.

MVC separates an application into three distinct, independent components that interact with each other:

+   **Models** are objects that implement the functionality for creating, reading, updating and deleting (known as CRUD tasks) specific pieces of information about the application, as well as any other associated logic and behavior. In a to-do list application, for example, there would be a task model providing methods to access all the information about the tasks such as names, due dates and completed tasks. This data will often be stored in a database or some other container.

+   **Views** provide a visual representation of the model showing all the relevant information. In a web application, this would be the HTML displayed on a web page. Views also provide a way for users to interact with an application,