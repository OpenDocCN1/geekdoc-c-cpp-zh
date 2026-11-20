# # How to build a node express app with MongoDB to store and serve content

Building an application with a combination of both using express and MongoDB is quite common nowadays.

When working with JavaScript web based applications, one will normally here of the term MEAN stack.

+   - The term MEAN stack refers to a collection of JavaScript based technologies used to develop web applications.
+   - MEAN is an acronym for MongoDB, ExpressJS, AngularJS and Node.js.

Hence, it's always good to understand how Node.js and MongoDB work together to deliver applications which interact with backend databases.

Let's look at a simple example of how we can use "express" and "MongoDB" together. Our example will make use of the same Employee collection in the MongoDB EmployeeDB database.

We will now incorporate Express to display the data on our web page when it is requested by the user. When our application runs on Node.js, one might need to browse to the URL http://localhost:3000/Employeeeid.

When the page is launched, all the employee id in the Employee collection will be displayed. So let's see the code snippet in sections which will allow us to achieve this.

**Step 1)** Define all the libraries which need to be used in our application, which in our case is both the MongoDB and express library.