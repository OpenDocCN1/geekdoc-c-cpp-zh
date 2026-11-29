# # Introduction

As you've written web pages so far, you may have found yourself wishing that HTML were more like a programming language. Many pages have large amounts of redundant content that must be copied and pasted many times throughout the page. For example, perhaps your page has 10 divs that contain almost identical formatting and text. It's a shame you couldn't have used a for loop or a function to capture and eliminate the redundancy. There is also redundancy between pages, where several pages on a site have the same header or footer areas or otherwise share content. HTML itself has no way of expressing this similarity in a compact way.

Another drawback of the pages we've created so far is that their contents are static and never change. It's useful to be able to create dynamic web pages, whose content changes with each visit or upon specified events. For example, you might want a page that counts how many "hits" or visits it receives. Or you might want a page that displays a random quotation at the bottom, or a different header image on each page reload.

In this chapter we'll learn the basics of a language called PHP that enables us to address all of the above issues and more. Using PHP you can create pages that take advantage of data and resources on a web server and present it to the user in dynamic ways.

+   # Chapter Outline
+   5.1 Server-Side Basics
+   5.1.1 Lifecycle of a Web Request
+   5.1.2 Introduction to PHP
+   5.2 PHP Basic Syntax
+   5.2.1 The print Statement
+   5.2.2 Types
+   5.2.3 Arithmetic
+   5.2.4 Variables
+   5.2.5 Strings
+   5.2.6 Comments
+   5.2.7 Boolean Logic
+   5.2.8 Control Statements
+   5.2.9 Errors and Debugging
+   5.3 Embedded PHP
+   5.3.1 Embedding PHP in HTML
+   5.3.2 Expression Blocks
+   5.4 Advanced PHP Syntax
+   5.4.1 Functions
+   5.4.2 Including Files
+   5.4.3 Arrays
+   5.4.4 The foreach Loop
+   5.4.5 File I/O
+   5.4.6 Classes and Objects
+   5.5 Case Study: Word of the Day
+   5.5.1 Index Page
+   5.5.2 Word Definition Page
+   5.5.3 Final File Contents

# ## 5.1 Server-Side Basics

In this section we'll briefly discuss some background information about how code is run on a web server and what it means to write a dynamic server-side web page. We'll also discuss the PHP language's history and general design philosophies behind it.

# ### 5.1.1 Lifecycle of a Web Request

When a client's browser requests a simple .html file from the server, the web server software (such as Apache or IIS) reads that file from the disk and sends its contents back over the network connection to the client. Such content is called static content or fixed content. But you have also seen pages that were not static. For example, if two people visit http://www.facebook.com/home.php, they see two very different pages. How does the same URL display two completely different things?