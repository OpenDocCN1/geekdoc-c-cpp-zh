
written to the body of the response, in neither, or in both? Justify your answer. How could you test your hypothesis?

6.7. As the Greeting servlet (Figure 6.17 and Figure 6.18) demonstrated, session can be used as a means of determining whether or not a user has signed in, and, if signed in, including user-specific data on subsequent pages. Explain how Kim, a user of such a servlet, could simultaneously allow one of her friends to access this servlet as if they were also signed in as Kim, even though the friends don't know Kim's sign-in name and don't have access to Kim's machine. (Hint: What is the major difference from a user's viewpoint between sessions maintained by cookies and by URL rewriting?)

6.8. Figure 6.31 contains a synchronized method named readAndReset() that inputs a value from a file and then writes to the file. Explain how thread-related errors could occur if this method were rewritten as two separate synchronized methods, one performing the input and the other performing the write. (This illustrates the fact that individually synchronizing every access to a shared resource does not necessarily prevent every possible synchronization error.)

6.9. Assume that the incr() method of Figure 6.31 was not synchronized. Describe two different scenarios that could produce unwanted behaviors by the CounterReader/CounterWriter application as a result of concurrency.

## Research and Exploration

6.10. In the JWSDP 1.3 version of Tomcat, if a servlet throws an exception to the Tomcat server (rather than catching exceptions in the servlet itself), then the server may or may not return an HTML document containing an error message to the browser.

- (a) Try writing one or more servlets that purposely throw exceptions, and perform experiments with your servlet(s) in order to determine the conditions that must be met in order for an error message to be displayed in the client browser when an exception is thrown.
- (b) View the server logs to determine which log file contains server-generated exception tracebacks.
- (c) Write a servlet that generates a complete HTML document that is displayed in the client browser (so that from the user's perspective processing is successful) while also throwing an exception that is recorded in the server log (so that from the server's perspective processing is not successful).

6.11. Cookies and security.

- (a) Assume that someone eavesdropping on a network has obtained another user's session ID from an HTTP request sent by that user. How could this information be used to spoof the servlet that generated the session ID into allowing the eavesdropper to access the servlet as if the eavesdropper were sending a request that was part of the same session?
- (b) Consider a servlet that is accessed using the secure HTTPS protocol. Imagine that the servlet sets a cookie named SECRETDATA on each client that accepts cookies. Also assume that the document returned by the servlet contains HTTP (not HTTPS) references to images on the same server that hosts the servlet. Explain why, if no precautions are taken, an eavesdropper can obtain the value of SECRETDATA. Look up the setSecure() method of the Cookie class, and show how it could be used to avoid this problem with SECRETDATA.

- (c) Combining your answers to the previous two parts of this question, if a JSESSIONID cookie is used to store the session ID for a servlet accessed using the HTTPS protocol, what can you assume about this cookie in any “good” implementation of the Java Servlet API?
- (d) How could you test your server to determine whether or not it implements the JSESSIONID cookie as it should? Perform the test and report your findings.
- (e) How can storing log-in information in cookies be a security risk, even if the cookies storing this information are always sent using secure communications and assuming that the server itself is secured against external attacks? Illustrate the problem by writing a servlet that sets a cookie (that is “secure” because setSecure() has been called on it) and showing how to obtain the cookie’s value without the need for eavesdropping or knowing anything about the server’s code.

6.12. One of the criteria used by encodeURL() to decide whether or not to include a session ID on a URL is whether the server has evidence that the client supports cookies. Give another criterion—related to the URL to be rewritten—that should be considered from a security viewpoint before adding session ID to a URL. Test your server to see whether or not it uses this criterion, and report your results.

## Projects

### 6.13. Automatic log-in.

- (a) Implement a servlet that presents a new user with a form containing fields for entering a user name and password (the latter should use an appropriate type of input element). The form should also contain a checkbox, initially unchecked, labeled “Check to log in automatically in the future.” If the user checks the box and successfully logs in (that is, the user name and password are both “CSiSCoolStuff”), then the user name and password should be stored in two cookies (you may assume that cookies are enabled on the client). After successfully logging in, the user should see page that says “Logged In Successfully.” An unsuccessful attempt to log in should return the user to a page with an error message followed by the original log-in form, with the checkbox checked if it was checked on the previous form and unchecked otherwise. On subsequent visits, the servlet should attempt to log the user in using cookie information, if available. If it fails, the user should see a “Welcome Back” page, with the cookies to expire after six months.
- (b) Extend the program in (a) so that if it tries to store the user name and password in cookies but fails, it will display a message on the “Logged In Successfully” page informing the user that cookies must be enabled in order to automatically log in.

### 6.14. High-low game.

- (a) Write a servlet that plays the too-high-too-low number guessing game. If the servlet receives an HTTP GET request, it should pick a number between 1 and 1000 randomly (using java.util.Random) and display a form on which the user can enter a guess (Figure 6.39). It should also start a session containing, as an attribute, the number that this user must guess (it may assume for now that cookies are enabled). The servlet may contain other attributes as well, if desired. If the servlet receives an HTTP POST request with a stored session attribute that matches the guess contained in the POST, again the number stored in the session, the user should see a page congratulating the user. Otherwise, the user should be told whether

![](img/c6d57da9075e1512a2e36abf96b9b0f2_377_0.png)

FIGURE 6.39 Initial page produced by servlet playing the high-low game.

the guess was too high or too low and be presented with a form on which the next guess can be entered.
- (b) Modify your servlet so that if it receives a POST request that does not correspond to a valid session ID, it displays an appropriate message on the form used to input guesses (Figure 6.40).
- (c) Modify the high-low servlet so that it will function properly even if the client does not allow cookies.

### 6.15. Book exchange.

- (a) Write one or more servlets that will facilitate buying and selling used textbooks. Users should be able to post books for sale and search for books to buy by ISBN. Specifically, book sellers should enter their identifying information—name, e-mail address, phone number—one time per session, and then enter one or more books to be offered for sale. Information about each book should be entered on a separate page and include ISBN, condition of the book, and price. Sellers should be able to submit arbitrarily many book description pages. Book buyers should be able to enter an ISBN and see a table listing all copies of the book available for sale (Figure 6.41). If no copies of the specified book are available, a message to this effect should be displayed.

You may want to use something like the following data structure to store the information entered by users. The overall structure is a Hashtable that uses ISBNs as the keys. For each ISBN key present in the Hashtable, I store an ArrayList

![](img/c6d57da9075e1512a2e36abf96b9b0f2_377_1.png)

FIGURE 6.40 Page displayed if POST request to high-low servlet does not contain a valid session ID.
