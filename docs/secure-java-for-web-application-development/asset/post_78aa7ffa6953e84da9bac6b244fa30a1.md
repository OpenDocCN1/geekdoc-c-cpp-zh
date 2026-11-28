
Stored XSS attacks are successful because of the lack of user input validation and output encoding. The application interprets the input as HTML and therefore executes the malicious script, leading to a successful XSS attack—for instance, a travel Web application that allows users to enter reviews about their travel experiences and to book travel packages on the Web application. If this site is vulnerable to stored XSS, an attacker may be able to input a malicious JavaScript that redirects the user to the attacker’s page, from where malware is downloaded onto the user’s system or the user’s browser is taken control of. The following could be the way attack would happen:

- A legitimate user would authenticate to the application and log in.
- The user clicks on the link of his/her destination of choice to read reviews.
- As soon as the page loads, the malicious script entered by the attacker is executed and the user is redirected to another site, where malware is downloaded onto his/her system.

The above example is one of the many possibilities that might occur in the case of a stored XSS attack.

### 12.2.3.1.2 Reflected XSS

Reflected XSS is an attack where the attacker enters the malicious input into an input field of a Web application and the script executes without storing the values in a database or a file. Reflected XSS is the most common type of XSS found in the world today and is the most pernicious Web application vulnerability. Reflected XSS is commonly used in phishing attacks where the phisher discovers a XSS vulnerability on a Web application and sends the malicious URI to unsuspecting browsers, who are directed to the URI; the script executes when the user access the site and transmits the user’s session details to the attacker, who can use the session ID to log on as a legitimate user of the application. Chapter 5 contains a detailed explanation of a XSS-based phishing attack.

The tester should use certain XSS vectors, described in the following sections, to test for stored and reflected XSS vulnerabilities in the application.

### 12.2.3.1.3 Basic XSS Vectors

The tester needs to perform validation checks against input fields that store information in the database—for instance, fields that allow the application to edit details such as the first name, last name, address, and picture, among others fields. The tester may also be able to perform XSS using nontext fields such as radio buttons and check-boxes, if the validation of input is weak or nonexistent. The tester should try entering XSS attack vectors like the following:

```
<script>alert(document.cookie)</script>
```

Figure 12.12 displays the execution of a malicious JavaScript injected by an attacker, which is executed.

### 12.2.3.1.4 Filter Evasion XSS Vectors

We are already aware that validation of user input is one of the methods to prevent XSS attacks against the Web application. However, oftentimes developers employ weak input validation

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_295_0.png)

Figure 12.12 Basic XSS vector being executed by a vulnerable web application.

routines like blacklisting (disallowing known bad inputs) like the use of "<" or ">" or the <script> tag. There are several XSS attacks that are created to bypass these filters like encoding the malicious input <script>alert('XSS')</script> to form this:

```
%3Cscript%3Ealert('XSS')%3C%2Fscript%3E
```

This is the encoded version of the malicious JavaScript that will execute after bypassing the various blacklist filters designed to disallow <script> or other JavaScript methods like alert and so on. There are several XSS vectors that do not require the <script> tag to execute. Several XSS vectors execute while being embedded in other HTML tags like IMG, BODY, and META. Some examples of the same are as follows:

```
<body onload=;;;;;;;;;;;;;;;;;;;;alert('XSS:'+document.cookie);;;;
```

The above vector executes the JavaScript on the loading of the page. This displays the text XSS and the cookie value given to the user. Figure 12.13 shows the attack in action.

Another example of XSS attacks without the use of script tags is as follows:

```
<IFRAME SRC="javascript:alert('XSS:'+document.cookie);"></IFRAME>
```

This attack injects an IFRAME into the Web application and displays the text XSS followed by the session cookie. Figure 12.14 shows the attack in action.

There are several XSS vectors available all over the Internet. As XSS essentially relies on the browser and its rendering of HTML and JavaScript, there are certain XSS vectors that will only work on certain browser types. Security Specialist Robert Rsnake Hansen has an XSS cheat sheet, which is considered an exhaustive set of XSS attack vectors that may be used by testers and researchers to test Web applications for XSS vulnerabilities.

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_295_1.png)

Figure 12.13 Use of the BODY tag to perform an XSS attack.

The XSS Cheat Sheet may be found at http://www.ha.ckers.org/xss.html.

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_296_0.png)

Figure 12.14 Use of the IFRAME HTML tag as an XSS vector.

### 12.2.3.2 Testing for SQL Injection Vulnerabilities

SQL injection has the infamy of being the most devastating attack against Web applications. SQL injection has also been discussed in Chapters 5 and 10. In an SQL injection attack, the attacker injects or inputs an SQL query into the application’s input field(s) and is able to extract sensitive information from the database, as a result of the crafted query to the database. Databases are the storehouses of information that is accessed by Web applications for their CRUD operations. SQL injection relies on the Web application’s incorrect parsing of SQL commands in a way that user input is parsed as an SQL command by the application to give rise to SQL injection.

The first test that a tester can run is by entering a (') or (") in the input field along with the input. The (') is used as a string terminator and the (") is used to indicate the end of an SQL statement. If the application does not filter the following characters, then the application would throw an error or an exception. This error essentially indicates that the application is unable to create the SQL due to the presence of a character that is part of a dynamically generated SQL statement. Vulnerable application error pages throw detailed error messages where the SQL exception is highlighted along with the full stack trace and the line at which the exception condition occurred.

SQL injection has also been used to bypass authentication mechanisms. For instance, a Java application generates an SQL statement to verify the user entered username and password against the database of usernames and passwords. A vulnerable SQL statement might look something like this:

```
*SELECT * FROM USERS where username = '' + request.
getParameter("username") + '' AND password = '' + request.
getParameter("password") + ''
```

Such statements are vulnerable to SQL injection as they dynamically generate SQL queries from user input with little or no filtering of user input. The tester can test the authentication mechanism by entering the following user input in the username and password input fields:

- 1' OR '1'='1

The query that will be dynamically generated is as follows:

```
SELECT * FROM USERS where username = '1' OR '1'=1 AND PASSWORD = '1' OR '1'=1
```

This query bypasses the authentication system of the application, as '1=1 is an always true condition and the database query will yield the user table being available to the tester.

Another attack that can be performed is against an application's email-password feature. The application provides an input field where the user must enter a validly registered email for the forgotten password to be emailed to the user. A vulnerable application will construct the statement as so:

```
"SELECT email from users where email = '" + request.getParameter(email) + "' '"
```

The tester can enter the same attack vector as given above to circumvent the control provided by the email-password feature and compromise the user tables in the Web application.

SQL injection attacks may be much more advanced than the ones covered in this section. There are several cases of attacks where databases have been deleted because of SQL injection coupled with inappropriate access control set up on the database. SQL injection is quite an exhaustive topic by itself and requires supplemental reading to provide a greater insight into the sphere of testing.

## 12.3 Summary

In this chapter we began by exploring the approach that an organization or individual can adopt for assessing a Web application for security. As a part of Web applications security testing, we delved into the concepts of black-box and white-box testing for Web applications to understand different dimensions of Web application security testing, with a focus on black-box testing, exploring vulnerability assessments and penetration tests. Certain tools that may be used for conducting vulnerability assessments and penetration tests for Web applications were highlighted and explained. Practical security testing techniques were explored in detail. Information gathering and enumeration, Web application access control testing, and testing for data validation were discussed in detail.
