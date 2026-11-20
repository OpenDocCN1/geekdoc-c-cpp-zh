# Section 30.3 Ajax

+   The term Ajax—short for Asynchronous JavaScript and XML—was coined by Jesse James Garrett of Adaptive Path, Inc., in February 2005 to describe a range of technologies for developing highly responsive, dynamic web applications.

+   Ajax separates the user interaction portion of an application from its server interaction, enabling both to proceed asynchronously in parallel. This enables Ajax web-based applications to perform at speeds approaching those of desktop applications.

+   Ajax makes asynchronous calls to the server to exchange small amounts of data with each call. Where normally the entire page would be submitted and reloaded with every user interaction on a web page, Ajax reloads only the necessary portions of the page, saving time and resources.

+   Ajax applications typically make use of client-side scripting technologies such as JavaScript to interact with page elements. They use the browser’s XMLHttpRequest object to perform the asynchronous exchanges with the web server that make Ajax applications so responsive.

+   In a traditional web application, the user fills in a form’s fields, then submits the form. The browser generates a request to the server, which receives the request and processes it. The server generates and sends a response containing the exact page that the browser will render. The browser loads the new page, temporarily making the browser window blank. The client waits for the server to respond and reloads the entire page with the data from the response. While such a synchronous request is being processed on the server, the user cannot interact with the web page. This model yields “choppy” application performance.

+   In an Ajax application, when the user interacts with the page, the client creates an XMLHttpRequest object to manage a request. This object sends the request to the server and awaits the response. The requests are asynchronous, so the user can interact with the application on the client side while the server processes the earlier request concurrently. Other user interactions could result in additional requests to the server. Once the server responds to the original request, the XMLHttpRequest object that issued the request calls a client-side function to process the data returned by the server. This callback function uses partial page updates to display the data in the existing web page without reloading the entire page. At the same time, the server may be responding to the second request and the client side may be starting to do another partial page update.

+   Partial page updates help make web applications more responsive, making them feel more like desktop applications.

# Section 30.4 Adding Ajax Functionality to the Validation App

+   The Faclets elements that will be submitted as part of an Ajax request and the Faclets elements that will participate in the partial page updates must have :id attributes.

+   When you nest an :ajax element (p. 1295) in an :h:commandButton element, the :f:ajax element intercepts the form submission and makes an Ajax request instead.

+   The :f:ajax element’s execute attribute (p. 1295) specifies a space-separated list of element ids—the values of these elements are submitted as part of the Ajax request.

+   The :f:ajax element’s render attribute (p. 1295) specifies a space-separated list of element ids for the elements that should be updated via partial page updates.

# Self-Review Exercise

# 30.1 Fill in the blanks in each of the following statements.

+   a) Ajax is an acronym for _______.

+   b) A(n) _______ allows the server to manage a limited number of database connections and share them among requests.