
## Working with Registered Users

Suppose that you've created an online community, or a portal, or some other type of application that users can “join.” The process usually involves a registration form, where the user creates a username and password and completes an identification profile. From that point forward, each time a registered user logs in to the system, you can grab the user’s identification information and store it in the user’s session.

The items you decide to store in the user’s session should be those items you can imagine using quite a bit—and that would be inefficient to continually extract from the database. For example, suppose that you have created a portal in which users are assigned a certain level, such as administrator, registered user, anonymous guest, and so forth. Within your display modules, you would always want to check to verify that the user accessing the module has the proper permissions to do so. Thus, “user level” is an example of a value stored in the user’s session, so that the authentication script used in the display of the requested module only has to check a session variable—there is no need to connect to, select, and query the database (except to validate that data further down the chain).

## Working with User Preferences

If you are feeling adventurous in the design phase of a user-based application, you might build a system in which registered users can set specific preferences that affect the way they view your site. For example, you might allow your users to select from a predetermined color scheme, font type and size, and so forth. Or, you might allow users to turn “off” (or “on”) the visibility of certain content groupings.

You can store each of those functional elements in a session. When the user logs in, the application loads all relevant values into the user’s session and reacts accordingly for each subsequently requested page. Should the user decide to change her preferences, she could do so while logged in—you could even prepopulate a “preferences” form based on the items stored in the session instead of going back to the database to retrieve them. If the user changes any preferences while she is logged in, simply replace the value stored in the $_SESSION superglobal with the new selection—no need to force the user to log out and then log back in again.

## Understanding Local and Session Storage in the Browser

The two scenarios just described can also be performed entirely within the browser itself, using mechanisms in HTML5 called local and session storage. Both local and session storage can be used to enhance a user’s experience with a website by reducing the latency inherent in continually requesting data from the web server.

Local and session storage in the browser do the same thing; the difference is the duration of time they perform their jobs. Local storage allows you to persist data in the user’s browser until he explicitly deletes it. This is great for long-term storage of preferences, but really bad when the computer is shared with others since the data will persist even after the browser is closed or the computer is shut down. On the other hand, items in session storage persist only as long as the tab, window, or browser is opened.

To place items in local or session storage, you can use JavaScript to access the HTML5 Web Storage API, like so:

```
localStorage.setItem("loggedIn", true);
sessionStorage.setItem("displayName", "Jane");
```

To access these values later, you can use JavaScript again:

```
var loggedIn = localStorage.getItem("loggedIn");
var displayName = sessionStorage.getItem("displayName");
```

You can learn more about the HTML5 Web Storage API at https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API/.

## Summary

In this chapter, you looked at different ways of saving state in the stateless protocol of HTTP, including setting a cookie and starting a session. All methods of saving state use some manner of cookies or information in the HTTP headers, sometimes combined with the use of files or databases.

You learned that a cookie alone is not intrinsically reliable and cannot store much information. However, it can persist over a long period. Approaches that write information to a file or database involve some cost to speed and might become a problem on a popular site; this is a matter to explore with your systems administrators.

About sessions themselves, you learned how to initiate or resume a session with session_start(). When in a session, you learned how to add variables to the $_SESSION superglobal, check that they exist, unset them if you want, and destroy the entire session.

## Q&A

> Q. What will happen to my application if users disable cookies?
>
> A. Simply put, if your application relies heavily on cookies and users have cookies disabled, your application won’t work. However, you can do your part to warn users that cookies are coming by announcing your intention to use cookies, and also by checking that cookies are enabled before doing anything “important” with your application. The idea being, of course, that even if users ignore your note that cookies must be turned on in order to use your application, specifically disallowing users to perform an action if your cookie test fails will get their attention!

Q. Should I be aware of any pitfalls with session functions?

A. The session functions are generally reliable. However, remember that cookies cannot be read across multiple domains. So, if your project uses more than one domain name on the same server (perhaps as part of an ecommerce environment), you might need to consider disabling cookies for sessions by setting the

```
session.use_cookies
```

directive to 0 in the php.ini file.

## Workshop

The Workshop is designed to help you review what you've learned and begin putting your knowledge into practice.

## Quiz

- 1. Which function would you use to start or resume a session within a PHP script?
- 2. Which PHP function can return the current session's ID?
- 3. If you want to store user preferences for a long period of time on the client side, would you use local storage or session storage?

## Answers

- 1. You can start a session by using the `session_start()` function within your PHP script.
- 2. You can access the session's ID by using the `session_id()` function in your PHP script.
- 3. You would use local storage, but be careful if your use case includes using shared devices.

## Exercises

- Create a script that uses session functions to track which pages in your environment the user has visited.
- Create a new script that lists for the user all the pages she has visited within your environment, and when.

This page intentionally left blank

## What You'll Learn in This Chapter:

- How HTML forms work
- How to create the front end of an HTML form
- How to name pieces of form data
- How to include hidden data in forms
- How to choose the correct form input controls for the situation
- How to validate form data
- How to submit form data
- Using the form object with JavaScript
- How to access information from forms using PHP
- How to create a single document that contains both an HTML form and the PHP code that handles its submission
- How to save state with hidden fields
- How to use forms and PHP to send email

Web forms enable you to receive feedback, orders, or other information from the users who visit your web pages. If you've ever used a search engine such as Google or Bing, you're familiar with HTML forms—those single-field entry forms with one button that, when clicked, gives you all the information you are looking for and then some. Product order forms are also a standard use of forms; if you've ordered anything from Amazon.com or purchased something on an eBay seller, you've used forms.

In this chapter, you'll learn how to create your own forms, including both the front-end display and the back-end processing.

## How HTML Forms Work

An HTML form is part of a web page that includes areas where users can enter information to be sent back to you, to another email address that you specify, to a database that you manage, or to another system altogether, such as a third-party management system for your company's lead-generation forms, such as Salesforce.com.
