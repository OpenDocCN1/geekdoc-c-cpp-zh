and rendering phases) and are fired as extra-page situations evolve. Let's briefly review the events and then attack the topic with an in-depth discussion of the page life cycle.

| Event | Description |
|---|---|
| AbortTransaction | Occurs for ASP.NET pages marked to participate in an automatic transaction when a transaction aborts |
| CommitTransaction | Occurs for ASP.NET pages marked to participate in an automatic transaction when a transaction commits |
| DataBinding | Occurs when the DataBind method is called on the page to bind all the child controls to their respective data sources |
| Disposed | Occurs when the page is released from memory, which is the last stage of the page life cycle |
| Error | Occurs when an unhandled exception is thrown. |
| Init | Occurs when the page is initialized, which is the first step in the page life cycle |
| InitComplete | Occurs when all child controls and the page have been initialized |
| Load | Occurs when the page loads up, after being initialized |
| LoadComplete | Occurs when the loading of the page is completed and server events have been raised |
| PreInit | Occurs just before the initialization phase of the page begins |
| PreLoad | Occurs just before the loading phase of the page begins |
| PreRender | Occurs when the page is about to render |
| PreRenderComplete | Occurs just before the pre-rendering phase begins |
| SaveStateComplete | Occurs when the view state of the page has been saved to the persistence medium |
| Unload | Occurs when the page is unloaded from memory but not yet disposed of |

# The Eventing Model

When a page is requested, its class and the server controls it contains are responsible for executing the request and rendering HTML back to the client. The communication between the client and the server is stateless and disconnected because it's based on the HTTP protocol. Real-world applications, though, need some state to be maintained between successive calls made to the same page. With ASP, and with other server-side development platforms such as Java Server Pages and PHP, the programmer is entirely responsible for persisting the state. In contrast, ASP.NET provides a built-in infrastructure that saves and restores the state of a page in a transparent manner. In this way, and in spite of the underlying stateless protocol, the client experience appears to be that of a continuously executing process. It's just an illusion, though.