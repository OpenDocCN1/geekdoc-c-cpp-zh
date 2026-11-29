The following are some major goals of an attacker on your web site:

+   - Read private data (user names, passwords, credit card numbers, grades, prices)
+   - Change data (change a student's grades, prices of products, passwords)
+   - Spoofing (pretending to be someone they are not)
+   - Damage or shut down the site, so that it cannot be successfully used by others
+   - Harm the reputation or credibility of the organization running the site
+   - Spread viruses and other malware

The following are some of the various kinds of security concerns and attacks that can be performed against a web site or server, sorted in alphabetical order.

+   - Brute Forcing: Attempting to guess passwords, file/directory names, and other sensitive information by trying all possibilities until the correct one is discovered.
+   - Cross-Site Request Forgery (CSRF): Leading a user's browser into making requests from a malicious page to another site, one for which the browser has previously stored a session cookie, that perform malicious actions.
+   - Cross-Site Scripting (XSS) or HTML Injection: Inserting malicious HTML, or JavaScript content into a web page to be viewed or executed by others.
+   - Denial of Service (DoS): Making a computing resource unavailable to users, often by saturating the server with too many requests for it to handle.
+   - Exploits: Taking advantage of known security problems in underlying web server software (such as the Apache web server) to compromise the web server machine itself.
+   - Improper Error Handling: Showing inappropriately specific or revealing error messages on a web site, which can give information to an attacker such as sensitive data or hints about how to compromise the web server.
+   - Information Leakage: Allowing an attacker to look at data, files, etc. that he/she should not be allowed to see. A common form is to allow the client to browse directory contents on the server, which may contain files that user ought not to be allowed to see.
+   - Malicious file execution: Causing arbitrary file content to be executed as a server-side program (such as a PHP script). This often occurs when a web site allows users to upload files and then later view those files. The attacker can upload a PHP document containing malicious code and then view that document.
+   - Man-in-the-Middle: This term describes a variety of attacks that involve placing a malicious machine in the chain of network routers between a client and server, and using that machine to intercept and examine network traffic.
+   - Physical access attacks: If an attacker can physically walk up to your machine and access it, they will be able to compromise it.
+   - Privilege Escalation: Causing code to run as a "privileged" context, such as executing code as the "root" user on Unix/Linux systems.
+   - Session Hijacking: Stealing or otherwise obtaining data from another user's session cookie in order to access a web site masquerading as that user.
+   - Social Engineering: Tricking a user into willingly compromising the security of a web site, such as by sending a phony email to that user pretending to be from the web site and asking the user for their password (also called phishing).
+   - SQL Injection: Inserting malicious SQL database queries into a web site that reveal sensitive database data or make unwanted modifications to the data.