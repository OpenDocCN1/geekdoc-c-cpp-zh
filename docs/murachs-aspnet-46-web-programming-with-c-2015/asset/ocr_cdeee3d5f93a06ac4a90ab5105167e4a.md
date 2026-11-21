# # How to use session state

In chapter 1, you learned that HTTP is a stateless protocol. You also learned that ASP.NET uses session state to keep track of each user session and that you can use session state to maintain program values across executions of an application. Now, you'll learn how to use session state.

# ## How session state works

Figure 4-12 shows how session state solves the problem of state management for ASP.NET applications. As you can see, session state tracks individual user sessions by creating a session state object for each user's session. This object contains a session ID that uniquely identifies the session. This session ID is passed back to the browser along with the HTTP response. Then, if the browser makes another request, the session ID is included in the request so ASP.NET can identify the session. ASP.NET then matches the session with the session state object that was previously saved.

By default, ASP.NET sends the session ID to the browser as a cookie. Then, when the browser sends another request to the server, it automatically includes the cookie that contains the session ID with the request. In section 2, you'll learn more about how cookies work. You'll also learn how to implement session state by including the session ID in the URL for a page instead of in a cookie.

Although ASP.NET automatically uses session state to track user sessions, you can also use it to store your own data across executions of an application. This figure lists three typical reasons for doing that. First, you can use session state to maintain information about the user. After a user logs in to an application, for example, you can use the login information to retrieve information about the user from a file or a database. Then, you can store that information in the session state object so it's available each time the application is executed.

Second, you can use session state to save objects that the user is working with. To illustrate, consider a maintenance application that lets the user change customer records. In that case, you can save the customer record that's currently being modified in the session state object so it's available the next time the application is executed.

Third, you can use session state to keep track of the operation a user is currently performing. For example, if a maintenance application lets the user add or change customer records, you can save an item in the session state object that indicates if the user is currently adding or changing a record. That way, the application can determine how to proceed each time it's executed.