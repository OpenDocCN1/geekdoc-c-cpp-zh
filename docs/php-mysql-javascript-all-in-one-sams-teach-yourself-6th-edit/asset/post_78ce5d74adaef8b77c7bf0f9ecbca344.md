
## Answers

- 1. The statement is false. You must always include the parentheses in your function calls, whether or not you are passing arguments to the function.

- 2. You must use the return keyword.

- 3. Use the class keyword, like so:

```
class emptyClass {
}
```

- 4. Variables declared private can only be used in the class itself.

- 5.

```
$age = 22;
if (($age >= 18) && ($age <= 35)) {
    echo "Youth message";
} else {
    echo "Generic message";
}
```

## Exercises

- Create a function that accepts four string variables, returns a string that contains an HTML table element, and encloses each of the variables in its own cell.

- Create a class called baseCalc() that stores two numbers as properties. Next, create a method called calculate() that prints the numbers to the browser.

- Now create classes called addCalc(), subCalc(), mulCalc(), and divCalc() that inherit functionality from baseCalc() but override the calculate() method, and then print the appropriate totals to the browser.

## CHAPTER 14

### Working with Cookies and User Sessions

## What You'll Learn in This Chapter:

- How to store and retrieve cookie information
- What session variables are and how they work
- How to start or resume a session
- How to store variables in a session
- How to destroy a session
- How to unset session variables
- What the differences are between a browser's local and session storage

In an online world controlled by HTTP—the Hypertext Transfer Protocol, or the way data is communicated on the Web—cookies and sessions are a means of storing and transferring small bits of information specific to you to help that communication along. For example, for the duration of the time you spend browsing an online shopping site, a bit of text stored in your web browser identifies your actions—such as adding an item to a shopping cart—as belonging to you.

Both JavaScript and PHP contain built-in language features for managing and keeping track of user information, including both simple cookies and all-encompassing user sessions.

## Introducing Cookies

You can use cookies within your JavaScript or PHP scripts to store small bits of information about a user. A cookie is a small amount of data stored by the user's browser in compliance with a request from a server or script. Each cookie consists of a name, value, and expiration date, as well as host and path information. Web browsers can handle up to 30 cookies for a single website, as long as the total amount of data stored is not more than 4KB.

After a cookie is set, only the originating host can read the data, ensuring that the user's privacy is respected. Furthermore, users can configure their browsers to notify them upon receipt of all cookies, or even to refuse all cookie requests. For this reason, cookies should be used in moderation and should not be relied on as an essential element of an environment design without first warning users.

## The Anatomy of a Cookie

Both JavaScript and PHP scripts can send cookies, and the underlying structure of the information that is sent through HTTP's headers that might look something like this:

```
HTTP/1.1 200 OK
Date: Sat, 15 Jul 2017 10:50:58 GMT
Server: Apache/2.4.18 (Ubuntu) PHP/7.1.6
X-Powered-By: PHP/7.1.6
Set-Cookie: vegetable=artichoke; path=/; domain=yourdomain.com
Connection: close
Content-Type: text/html
```

This example is specific to a cookie being sent via PHP, but the types of information sent are the same. In this example, the Set-Cookie header contains a name/value pair, a path, and a domain. If set, an expiration field provides the date at which the browser should “forget” the value of the cookie. If no expiration date is set, as in this example, the cookie expires when the user’s session expires—that is, when he closes his browser.

The path and domain fields work together: The path is a directory found on the domain, below which the cookie should be sent back to the server. If the path is a slash (/), which is common, that means the cookie can be read by any files below the document root. If the path is /products/, the cookie can be read only by files within the /products/ directory of the specific website.

The domain field represents the Internet domain from which cookie-based communication is allowed. For example, if your domain is www.yourdomain.com and you use www.yourdomain.com as the domain value for the cookie, the cookie will be valid only when the user browses the www.yourdomain.com website. This could pose a problem if you send the user to some domain like www2.yourdomain.com or billing.yourdomain.com within the course of his browsing experience, because the original cookie will no longer work. Therefore, it is common simply to begin the value of the domain slot in cookie definitions with a dot, leaving off the host (for example, .yourdomain.com). In this manner, the cookie is valid for all hosts on the “yourdomain.com” domain.

## Accessing Cookies

If your web browser is configured to store cookies, it keeps the cookie-based information until the expiration date. If the browser is pointed at any page that matches the path and domain of the cookie, it resends the cookie to the server. The browser’s headers might look something like this:

```
GET / HTTP/1.1
Connection: Keep-Alive
Mozilla/5.0 (Windows NT 10.0; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/51.0.2704.106 Safari/537.36
Host: www.yourdomain.com
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0
Accept-Encoding: gzip, deflate, sdch
Accept-Language: en-US
Cookie: vegetable=artichoke
```

A PHP script then has access to the cookie in the environment variable HTTP_COOKIE or as part of the $_COOKIE superglobal variable, which you may access three different ways:

```
echo $_SERVER['HTTP_COOKIE']; // will print "vegetable=artichoke"
echo getenv('HTTP_COOKIE'); // will print "vegetable=artichoke"
echo $_COOKIE['vegetable']; // will print "artichoke"
```

You can access the cookie in JavaScript via document.cookie, which returns all the cookies associated with the current document loaded in the web browser. Suppose you were to put a piece of JavaScript in your code like the following:

```
console(document.cookie);
```

In this case, it would print the contents of the cookies (vegetable=artichoke in this instance) in the console of the browser, which is typically accessible in the browser's Developer Tools (check the Help menu for your browser of choice).

## Setting a Cookie

In this section, you'll learn how to set cookies in PHP as well as in JavaScript. Cookies set by either language are completely accessible by the other (as well as languages not mentioned here) because these bits of information are ultimately stored in your web browser and appended to any server-side or client-side requests that are made. In other words, it doesn't matter how cookies get there; once they're there, they can be read.

You can set a cookie in a PHP script in two ways. First, you can use the header() function to set the Set-Cookie header. The header() function requires a string that is then included in the header section of the server response. Because headers are sent automatically for you, header() must be called before any output at all is sent to the browser:

```
header("Set-Cookie: vegetable=artichoke; expires=Sat, 15-Jul-2017 13:00:00 GMT; path=/; domain=.yourdomain.com");
```

Although not difficult, this method of setting a cookie requires you to build a function to construct the header string. Although formatting the date as in this example and URL-encoding the name/value pair are not particularly arduous tasks, they are repetitive ones. Fortunately, PHP provides a function that does all these things already: setcookie().

The setcookie() function does what its name suggests—it outputs a Set-Cookie header. For this reason, just as before, it should be called before any other content is sent to the browser.
