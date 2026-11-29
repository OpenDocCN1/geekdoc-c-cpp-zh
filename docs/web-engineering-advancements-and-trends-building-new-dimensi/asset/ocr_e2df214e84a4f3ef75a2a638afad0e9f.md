2. Parameter level bypass tests are designed to enumerate possible invalid inputs through customizing and combining input parameter selection and inter-value constraints e.g. a postal code text field accepting five chars automatically when users select the U.S. as a country in a registration form, while six must be allowed if Canada is selected. Offutt et al. (2004) proposed an algorithm to derive all possible input patterns in Web applications. However, care needs to be exercised with this approach, as the number of tests cases, in realistic scenarios, often suffers from a computational explosion (Sahil, 2006).

3. Control flow level bypass testing is verifying whether the system provides a proper response to an invalid system state that is reached by altering the control flow. The common way to break the normal flow of control involves navigating backwards and forwards, refreshing a page and entering a new URI.

Only value level bypass testing is covered in this paper, as only this form of bypass testing in is currently supported by the tool. The authors plan to expand the system to cover completely these other forms of bypass testing in the future.

# SUPPORTING BYPASS TESTING

# Description of State of the Art Support Tool: HTTPUNIT

Bypassing the browser and directly accessing the server is commonly realized via HTTPUNIT (httpunit.sourceforge.net/); a unit test framework that allows the implementation of automated test scripts for Web applications. HTTPUNIT works by emulating the browser in terms of form submission, frame handling, JavaScript, basic http authentication, cookies, and automatic page redirection. The ease of testing is improved through

the use of Java test code to examine returned pages either as text, as XML DOM, or containers of forms, tables, and links (Gold, 2008). Although developed for unit testing, as its name indicates, HTTPUNIT is also a powerful tool for creating test suites to ensure the total end-to-end functionality of Web applications.

HTTPUNIT can emulate an entire session by using a class called WebConversation to manage the requests, handle the cookies, and resolve URLs (Scheinblum, 2006). The WebRequest class represents requests to a server, while the WebResponse class encapsulates the reply. Once a request has been sent successfully, HTTPUnit utilizes several external systems to parse the HTML, XML and JavaScript code responses from the server side (CyberNeko, 2006; APACHE, 2008; Mozilla. org, 2008).

As a browser emulator, HTTPUNIT accepts all client-side input constraints by default, which makes it most suitable for the implementation of automated functional and acceptance tests. However, the default verification can be disabled to allow bypassing of all client-side validations to test the robustness and security of a Web-server directly through calling WebForm.newunvalidatedRequest() (to set any values in this request), or changing the original value in the form through

```
<form>.getScriptableObject().setParameterValue(<name>,<value>)
```

# The New Support Tool InputValidator

While HTTPUnit supports the bypass testing method, the user is still required to program and create a large number of test cases manually to cover all possible invalid inputs to test a modern Web server; potentially containing hundreds of form fields and requests. The enormity of the possible workload is clearly illustrated by the fact that Offutt et al. (2004) found it necessary to generate and execute 107 value level tests when