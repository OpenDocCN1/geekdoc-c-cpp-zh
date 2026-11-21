# # How state is handled in ASP.NET applications

Although it hasn't been mentioned yet, a web application ends after it generates a web page. That means that any data maintained by the application, such as variables or control properties, is lost. In other words, HTTP doesn't maintain the state of the application. This is illustrated in figure 1-8.

Here, you can see that a browser on a client requests a page from a web server. After the server processes the request and returns the page to the browser, it drops the connection. Then, if the browser makes additional requests, the server has no way to associate the browser with its previous requests. Because of that, HTTP is known as a stateless protocol.

Although HTTP doesn't maintain state, ASP.NET provides several ways to do so, as summarized in this figure. First, you can use view state to maintain the values of server control properties. For example, you can use view state to preserve the values of the items in a drop-down list. Because ASP.NET implements view state by default, you don't need to write any special code to use it.

Second, you can use session state to maintain data between executions of an application. To make this work, ASP.NET creates a session state object that is kept on the server whenever a user starts a new session. This session object contains a unique session ID, and this ID is sent back and forth between the server and the browser each time the user requests a page. Then, when the server receives a new request from a user, it can retrieve the right session object for that user. In the code for your web forms, you can add data items to the session object so their previous values are available each time a web form is executed.

Third, you can use an application state object to save application state data, which applies to all of the users of an application. For example, you can use application state to maintain global counters or to maintain a list of the users who are currently logged on to an application.

Fourth, you can use server-side caching to save data. This is similar to application state in that the data saved in the cache applies to all users of an application. However, caching is more flexible than application state because you have control over how long the data is retained.

Last, you can use the profile feature to keep track of user data. Although a profile is similar to a session state object, it persists between user sessions because it is stored in a database. Because profiles are used infrequently, they aren't presented in this book, but you will learn how to use the other four ways to handle state.