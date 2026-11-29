
```html
<p><img src="<?= $_SESSION["poweranimal"] ?>.png" alt="power animal" /></p>
<form action="">
<div><input type="submit" value="Reload" /></div>
<div><label><input type="checkbox" name="del" /> Start over?</label></div>
</form>
</body>
</html>
```

## Example 14.16 Modified power animal HTML content with Reset form

We can modify our PHP code at the start of the page to check whether the user has submitted the "Start Over" query parameter, del. If so, we'll erase the user's session and start a new one. The code we already wrote will see that the session variables have been wiped out and have no values, so it will start over by creating a new power animal and setting the page view count to 1. Notice Example 14.17 shows the new PHP code inserted into the file and the page appearance before and after checking the box and submitting the form to reset the data. Notice that a new power animal is chosen and the page welcomes the user as a new visitor.

```php
$animals = array("bee", "llama", "octopus", "rabbit", "squirrel", "yak");
session_start();

if (isset($_GET["del"])) {
    session_destroy(); # user submitted form back to erase data
    session_regenerate_id(TRUE);
    session_start(); # nuke old session and start a new session
}

# check whether the user has ever visited the page before in this session
if (!isset($_SESSION["poweranimal"]) || !isset($_SESSION["views"])) {
    ...
```

## Power Animal Finder

Welcome back! This is your visit #42.

Your power animal is the llama!

![](img/b9238616310716971170a44e5b96fc70_575_0.png)

- Reload
- [ ] Start over?

## Power Animal Finder

Welcome to our site, new visitor!

Your power animal is the yak!

![](img/b9238616310716971170a44e5b96fc70_575_1.png)

- Reload
- [ ] Start over?

## Example 14.17 Modified power animal PHP code to reset session data

## How Sessions are Stored and Managed

When a session is created in PHP, it sends back a cookie to the client with a name of PHPSESSID. The client is expected to return this key to the server on future page requests.

The session variables store into $_SESSION in your PHP code on the server are not stored on the client; the whole point of sessions are that these variables are maintained on the server. The actual implementation in PHP saves sessions into small files on the server's hard drive, one file per user session. The location of these files is somewhat system-dependent, but on a Linux server they are often stored into a temp directory with long file names such as /tmp/sess_fccl710719786987949c124. As the developer of a site, you do not need to know exactly where the session files are stored or not exactly what data is in each file; PHP manages this for you when you call session_start and the other provided session functions. The location of session data might be relevant to you if your site is hosted on a shared server, in which case you might need to change the session data storage directory by altering your server's PHP.ini settings or by calling the session_save_path function.

For large applications that receive lots of traffic, sometimes session data needs to be stored in a database or somewhere other than in individual files. PHP has a function called session_set_save_handler that allows you to completely customize how session data is loaded and stored. Because of the complexity of this function and the fact that it is needed only on very large systems, we do not discuss this function in detail in this textbook. See PHP's documentation if you need more information about it.

It can be hard for the server to tell when exactly a session is done. Ideally the session would be explicitly closed, such as by calling session_destroy when a user logs out of a web site. But many users don't explicitly log out of web sites; they just close their browser or navigate to some other page. When the user closes his/her browser, any temporary session cookies being stored on the client browser are discarded, but the browser doesn't notify the server that it has done so. In these cases, the server must make its best guess about when the session has become stale or no longer in use.

The session data files on the server store information about the most recent time they were accessed or modified. PHP uses this information to help figure out which sessions are still in active use and which are stale. After a given amount of time, session files are considered timed out and are discarded by the web server. You can alter the length of time that must elapse before a session is considered timed out by altering the server's PHP.ini settings or using the session_cache_expire function, which you can learn more about in the PHP online documentation.

## Self-Check

- 13. What are two shortcomings of cookies that are improved upon by using sessions?
- 14. Where is the actual data stored in a session? How does that machine find the data for a particular user?
- 15. How long does a session cookie last before it is thrown out?
- 16. What is the name of the PHP function for beginning a session?
- 17. Where does PHP store its session data variables? How do you set, get, and delete one?

## 14.4 Case Study: User Login System

In this case study we will build a basic web application that allows users to log in to access their grades at an elementary school. We will use sessions to implement the user login functionality. User data and other important site data will be stored in a database.

(In most larger web apps the developer doesn't write a user login system from scratch. There are several useful libraries that help implement user accounts and logins for you. It can be better to use one of these systems because they are written by experienced developers who understand login security issues. Nevertheless, we'll explore the basics of how a very basic login system might work.)

Every page on the site will have a common heading with the name of the school and a navigation bar to get to the four pages on the site.

- The front page, index.php
- The login / logout page, user.php
- The grades display page, grades.php (must be logged in to see grades)
- The teachers display page, teachers.php (must be logged in to see teachers)

Figure 14.6 and Figure 14.7 show the desired appearance of the front page of the site, index.php, and the user login page, user.php, respectively.

![](img/b9238616310716971170a44e5b96fc70_577_0.png)

Figure 14.6 Desired front page appearance

![](img/b9238616310716971170a44e5b96fc70_577_1.png)

Figure 14.7 Desired login page appearance

### 14.4.1 Basic HTML and CSS Content

Let's begin by outlining the HTML and CSS content that will appear on every page of the site. Since the pages share a large amount of common appearance, we'll put this content into shared files named top.php, bottom.php, and grades.css that can be included by each page in our site. Example 14.18 shows the initial versions of these three files. We make the navigation bar display horizontally by giving the unordered list an inline display style.

```html
<!DOCTYPE html>
<html>
<head>
<title>Springfield Elementary School</title>
<link href="grades.css" type="text/css" rel="stylesheet" />
</head>
<body>
<h1>Springfield Elementary Web Site</h1>
<ul id="navigation">
<li><a href="index.php">Main Page</a></li>
<li><a href="grades.php">Grades</a></li>
<li><a href="teachers.php">Teachers</a></li>
<li><a href="user.php">Log In/Out</a></li>
</ul>
<hr />
<p>Site design Copyright &copy; 2012 ScumCo.</p>
</body>
</html>
```

```css
#navigation li {
display: inline;
padding: 0.5em;
background-color: #ddd;
border: 3px outset gray;
margin: 1em 1em 2em 1em;
}
h1, #navigation, #flash {
text-align: center;
}
```

## Example 14.18 Initial contents of top.php, bottom.php, and grades.css

Now we can begin to work on each of the site's four main pages. The simplest to create is the front page, index.php. This page will mostly just consist of the common top and bottom files along with a bit of text in the middle welcoming the user. Example 14.19 shows this page's complete contents.

```php
<?php include("top.php"); ?>
<h2>Welcome</h2>
<p>This page allows you to log in to Springfield Elementary and check your grades, view your teachers, etc.</p>
<?php include("bottom.php"); ?>
```

## Example 14.19 Contents of index.php
