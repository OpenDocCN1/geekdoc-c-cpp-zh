
a response to be sent to the client. Therefore, no prints can occur on the PrintWriter object of the response after either of these methods has been called.

Finally, dealing with dates in Java can be tricky, so you might find an example of using the setDateHeader() method helpful. Recall that web browsers typically use the Expires response HTTP header as advice about how long the returned document should be kept in the browser cache. Roughly speaking, if the user revisits the page before the cached copy has expired, then the browser will return the copy from the cache. Otherwise, if the cached copy has expired, the browser will send another HTTP request to the server.

Now suppose that we would like to write servlet code that sets the Expires header field of a response so that the page contained in the response expires 10 seconds after it is served. We could do this using code such as the following:

```
import java.util.Calendar;
...
// Tell client to use cache for 10 seconds following an access
Calendar expires = Calendar.getInstance();
expires.add(Calendar.SECOND, 10);
response.setDateHeader("Expires", expires.getTime().getTime());
```

Two getTime() method calls are needed on the expires object because the first returns a date object and the second, on this returned object, returns a long representing the time in milliseconds, which is the date form we need. See the Java API Calendar documentation for additional methods and properties supplied by this class.

### 6.9.3 Support for Other HTTP Methods

In addition to doGet() and doPost(), five other methods defined by HttpServlet corresponding to HTTP 1.1 request methods can be overridden. These methods all have the same signatures as doGet() and doPost(). They are doDelete(), doHead(), doOptions(), doPut(), and doTrace(). Both doOptions() and doTrace() have default implementations that typically should not be overridden. The doHead() method is also automatically defined if the doGet() method is overridden by the servlet code.

## 6.10 Data Storage

Nearly all web applications—that is, software systems that include dynamic generation of HTML documents—interact with some form of data storage, usually either a file system or a database management system. For example, if you order a textbook from a Web site, the software implementing the site must have access to the current inventory of books being offered at the site and will also typically save your order in a data store of some type. Proper choice of a data storage mechanism and efficient implementation of software interacting with this mechanism is often crucial to developing a responsive and reliable web application.

However, storing data from within a web application is to a large extent the same as storing data from within any other software application, and therefore is not itself a web technology. Thus, many data storage topics—efficient use of file systems, database management, and so on—are beyond the scope of this textbook.

We do, however, cover a few Java topics related to data storage, for those not already familiar with these topics. To facilitate writing small example web applications, Appendix B covers Java object serialization, which provides a convenient (although not necessarily efficient) mechanism for storing data from a Java object in a file system. If you are already familiar with databases, Appendix C provides some guidance on connecting to a database from within a Java program using the Java Database Connectivity (JDBC™) API. The Microsoft Access and MySQL® database management systems are used as examples.

There is one aspect of data storage from within web applications that deserves further attention here: web applications generally involve concurrent processing, while many non-web applications do not. This, in turn, can significantly affect the way in which a program interacts with its data store, particularly when the data store is a file system. Concurrent processing within Java servlets is discussed in the next section.

## 6.11 Servlets and Concurrency

This section does not present any new Java servlet features. Instead, it deals with a server feature—concurrency—that can cause hard-to-find servlet errors if it is not understood and managed carefully.

### 6.11.1 Concurrency in Web Servers

Concurrent processing is a topic that is typically encountered in the study of operating systems, which must manage multiple user and system programs simultaneously. But concurrency is also encountered within certain software applications, particularly web-based applications. For example, if you have noticed a web browser loading several images at the same time, or have observed that the web browser can respond to your mouse clicks while it is still downloading information from a web server, then you have seen concurrent processing in action on the client side. However, while such concurrency is present in the browser itself, a client-side software developer typically doesn't need to deal explicitly with issues related to concurrent processing in his or her code. This is because each JavaScript function runs to completion, without interruption by other JavaScript functions.

On the server side, the situation is different. While there is a single user on the client side, there can be hundreds or even thousands of users accessing a web site nearly simultaneously. In order to efficiently handle all of these users, concurrent processing is vital. For example, if the servlet code handling an HTTP request from one user begins a disk input or output operation, a concurrent web server running on a single-processor system might temporarily suspend further instruction processing by that servlet while it allows a second servlet, handling an HTTP request for another user, to begin executing its instructions. The second servlet might then run to completion before the server chooses to continue the first servlet's instruction processing (see Figure 6.24).

Without concurrent processing, the second user's HTTP request could not begin to be processed until the first user's request was completed, and the CPU might sit virtually idle while waiting for the input/output operation of the first servlet to complete. Generally speaking, this idle time will lead to longer overall processing times if servlets are run sequentially—each running to completion before the next can begin—rather than concurrently. Furthermore, if many users are attempting to access a web site simultaneously,

![](img/c6d57da9075e1512a2e36abf96b9b0f2_356_0.png)

FIGURE 6.24 Schematic of server running servlets for two users concurrently.

### 6.11.2 Threads

In the example of concurrency in the preceding subsection, we said that processing of the first servlet was “suspended” at one point in time and then “resumed” at another time. In order to understand the problems that can arise as a result of this suspending and resuming, we need a more detailed understanding of these processes.

First, let me correct an oversimplification in the description of concurrent processing. It is actually not the web server that manages concurrent processing, but the Java Virtual Machine (Java VM) within which the server executes. The server’s role is to create a thread for each HTTP request that it receives. A thread is the Java VM’s abstract representation of the processing to be performed to accomplish a particular task, possibly concurrently with other tasks. In the case of a web server, the type of task we will be interested in is one that processes a single HTTP request in order to produce an HTTP response.

The Java VM maintains a data structure containing information about each of the threads that it is managing. So when we say that the server creates a thread for each HTTP request that it receives, we are, in essence, saying that it adds another element to the Java VM’s thread data structure. We will call the information stored in this data structure concerning a thread the state of the thread. We can think of the state of a newly created
