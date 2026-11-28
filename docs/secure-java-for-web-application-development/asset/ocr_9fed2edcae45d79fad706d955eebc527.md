![](bbox=[0.14, 0.105, 0.86, 0.21])

# Figure 12.12 Basic XSS vector being executed by a vulnerable web application.

routines like blacklisting (disallowing known bad inputs) like the use of “<” or “>” or the <script> tag. There are several XSS attacks that are created to bypass these filters like encoding the malicious input <script>alert(‘XSS’)</script> to form this:

```
%3Cscript%3Ealert('XSS')%3C%2Fscript%3E
```

This is the encoded version of the malicious JavaScript that will execute after bypassing the various blacklist filters designed to disallow <script> or other JavaScript methods like “alert” and so on. There are several XSS vectors that do not require the <script> tag to execute. Several XSS vectors execute while being embedded in other HTML tags like IMG, BODY, and META. Some examples of the same are as follows:

```
<body onload=;;;;;;;;;;;;;;;;;;;;alert('XSS:'+document.cookie);;;;
```

The above vector executes the JavaScript on the loading of the page. This displays the text XSS and the cookie value given to the user. Figure 12.13 shows the attack in action.

Another example of XSS attacks without the use of script tags is as follows:

```
<IFRAME SRC="javascript:alert('XSS:'+document.cookie);"></IFRAME>
```

This attack injects an IFRAME into the Web application and displays the text “XSS” followed by the session cookie. Figure 12.14 shows the attack in action.

There are several XSS vectors available all over the Internet. As XSS essentially relies on the browser and its rendering of HTML and JavaScript, there are certain XSS vectors that will only work on certain browser types. Security Specialist Robert “Rsnake” Hansen has an XSS cheat sheet, which is considered an exhaustive set of XSS attack vectors that may be used by testers and researchers to test Web applications for XSS vulnerabilities.

![](bbox=[0.14, 0.72, 0.86, 0.83])

# Figure 12.13 Use of the BODY tag to perform an XSS attack.

* The XSS Cheat Sheet may be found at http://www.ha.ckers.org/xss.html.