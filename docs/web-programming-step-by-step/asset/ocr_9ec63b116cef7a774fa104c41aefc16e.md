The code of logout.php is fairly short. The page simply destroys any data associated with the current session and tells PHP to use a new session ID for future sessions. For good measure, we'll redirect the browser back to the index page afterward.

```
session_destroy();
session_regenerate_id(TRUE);
header("Location: index.php");
```

# Example 14.30 Initial contents of logout.php

# 14.4.6 Adding "Flash" Messages

At this point our site is mostly complete. The core functionality works: the user is able to log in, view grades and teachers, and log out successfully. But the user experience leaves a bit to be desired. Several of our pages redirect to other pages, which can be confusing to the user. A user might ask, "I clicked on the grades page; why did I get the login page instead?" or, "I just typed my name and password, and it sent me back to the front page. Did I log in successfully or not?" Our site's user interface doesn't make it clear how one page connects to another.

It would be nice if we could display a quick message whenever we do a redirection from one page to another, so the user understands why he/she was redirected. A common web design pattern adopted by many web sites and libraries is to store a session variable called a "flash message" meant to be displayed once as a transition between pages. (The name has nothing to do with the Adobe Flash browser plug-in.)

The basic idea goes like this, when page A wants to redirect to page B:

+   - Page A sets a session "flash" variable to store its message.
+   - Page A redirects the browser to page B.
+   - Page B sees the "flash" message in the session variable and displays it to the user.
+   - Page B clears out the "flash" message so it won't be displayed again.

Since we'll be using flash messages when we redirect between pages, let's write a function for easy redirection from one page to another. The function will accept parameters for the URL to redirect to, and (optionally) the flash message text to show on that page once we go there. Example 14.31 shows the complete code.

```
# Redirects current page to the given URL and optionally sets flash message.
function redirect($url, $flash_message = NULL) {
    if ($flash_message) {
        $_SESSION["flash"] = $flash_message;
    }
    header("Location: $url");
    die;
}
```

# Example 14.31 Function for redirecting with optional "flash" message

Now that we have some code that will set a flash message, we need a way of displaying those flash messages in the page that we are redirecting to. The easiest way to do this is to put some new PHP code in top.php, because all of our pages begin with that code. This way we won't have to handle flash messages separately and redundantly in every page on our site.