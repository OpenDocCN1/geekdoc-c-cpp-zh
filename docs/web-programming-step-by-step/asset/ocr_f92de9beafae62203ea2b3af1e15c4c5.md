# Introduction

Most interesting web sites implement some kind of "stateful" interaction with their users where the site seems to remember information about the client across several pages. For example, the site might allow you to log in and remember who you are on future visits. Or the site might know how many times you have visited in the past or the time of your last visit, even if you did not explicitly log in.

The mechanism underneath these kinds of sites is called the cookie. Cookies are small pieces of data that enable sophisticated patterns of interaction between a site and a user. You may have heard of cookies while surfing the web, outside the context of programming.

In this chapter we will explore cookies in detail. We will discuss what cookies really are, common ways cookies are used, misconceptions about cookies, and how to use cookies to improve the web sites you develop. Later in the chapter we'll explore how to create sessions, which represent a higher abstraction built on top of cookies for even more advanced client/server interaction.

+   14.1 Cookie Basics
+   14.1.1 What is a Cookie?
+   14.1.2 Myths about Cookies
+   14.1.3 Lifecycle of a Cookie
+   14.1.4 How Cookies Are Stored
+   14.2 Programming with Cookies
+   14.2.1 Cookies in PHP
+   14.2.2 Cookies in JavaScript
+   14.2.3 A JavaScript Cookie Library
+   14.3 Sessions
+   14.3.1 Lifecycle of a Session
+   14.3.2 Sessions in PHP
+   14.4 Case Study: User Login System
+   14.4.1 Basic HTML/CSS Content
+   14.4.2 User Login Page
+   14.4.3 Grades and Teachers Pages
+   14.4.4 Restricting Access
+   14.4.5 Logging Out
+   14.4.6 Adding "Flash" Messages
+   14.4.7 Final File Contents

# 14.1 Cookie Basics

HTTP, the communication protocol that powers the web, is designed for a simple pattern of interaction for requesting individual documents. A client sends a request to a server, and the server sends back a response page. The server doesn't generally retain any memory about which clients have requested which pages, how many pages a given client has requested, or whether a given client has been to the site in the past. Since HTTP does not remember anything about the history or state of its communication, HTTP is called a stateless protocol.

![](bbox=[0.242, 0.7, 0.758, 0.897])

Figure 14.1 Web site remembering user information