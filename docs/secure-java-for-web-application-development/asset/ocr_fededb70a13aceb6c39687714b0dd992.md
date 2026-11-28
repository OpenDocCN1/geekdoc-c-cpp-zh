# 10 Secure Coding Practices for Java Web Applications....................217

+   10.1 Java Secure Coding Practices—An Overview............................217
+   10.1.1 A Case for Secure Coding Practices................................217
+   10.1.2 Java Secure Coding Practices—An Introduction....................218
+   10.2 Input Validation and Output Encoding................................218
+   10.2.1 The Need for Input Validation and Output Encoding...............218
+   10.2.1.1 What Is Validation of Input?....................................218
+   10.2.1.2 Why Validate Input?............................................218
+   10.2.1.3 Output Encoding................................................219
+   10.2.2 User Input Validation for Java Web Applications.................220
+   10.2.2.1 Success Factors for Input Validation .........................220
+   10.2.2.2 The Use of Regular Expressions................................222
+   10.2.2.3 Whitelist vs. Blacklist Validation............................222
+   10.2.3 Java Implementation for Input Validation and Output Encoding..224
+   10.2.3.1 Regex............................................................224
+   10.2.3.2 StringEscapeUtils..............................................224
+   10.2.3.3 URLEncoder/URLDecode...........................................225
+   10.3 Secure Database Queries............................................226
+   10.3.1 Need for Secure Database Access..................................226
+   10.3.1.1 Dynamic Use of Data to Construct SQL Query....................227
+   10.3.1.2 Use of PreparedStatement for Parameterizing SQL Queries.....228
+   10.3.1.3 Lack of Input Validation.......................................228
+   10.3.1.4 Flawed Error Handling..........................................228
+   10.4 Errors and Exceptions in Java......................................229
+   10.4.1 Relevance..........................................................229
+   10.4.2 Encapsulating Exception..........................................229
+   10.4.3 Reason............................................................229
+   10.4.4 Naming the Exceptions............................................230
+   10.4.5 Balancing the Catch..............................................230
+   10.4.6 Using Finally.....................................................230
+   10.4.7 Throw Early and Catch Late.......................................231
+   10.5 Summary.............................................................231

# SECTION IV TESTING JAVA WEB APPLICATIONS FOR SECURITY

# 11 Security Testing for Web Applications....................235

+   11.1 Overview of Security Testing for Web Applications................235
+   11.1.1 Security Testing for Web Applications—A Primer..................235
+   11.1.1.1 Black-Box Testing..............................................236
+   11.1.1.2 White-Box Testing..............................................237
+   11.1.2 Need for Web Application Security Testing.......................237
+   11.1.2.1 Cost Savings...................................................237
+   11.1.2.2 Reputation.....................................................237
+   11.1.3 Security Testing Web Applications—Some Basic Truths...........238
+   11.1.3.1 Reliance on Automated Vulnerability Assessment Tools........238
+   11.1.3.2 Segregation of Duties..........................................239
+   11.1.3.3 Knowledge of Testers...........................................239