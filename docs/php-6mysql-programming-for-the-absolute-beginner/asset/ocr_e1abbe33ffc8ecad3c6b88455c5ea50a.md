```
HERE;
?>
</body>
</html>
```

# Starting the Session

Session variables usually use cookies, and for technical reasons, cookie information must be sent to the client before any text is written to the page. (The cookie information must be sent in the document header, and PHP sends a document header automatically as soon as text is written, so you must explicitly set up the session first to prevent this... Whew. Did you really want to know that?)

Any program that uses sessions should have a special PHP snippet at the very beginning that looks like this:

```
<?php session_start() ?>
```

![](bbox=[0.08, 0.48, 0.2, 0.55])

The session_start() code should be the very first line of your PHP program. If there is any HTML or PHP in front of this code, the session will not work correctly. Even blank spaces have been known to cause problems. Be sure to place this line at the very top of your program if you want to use a session variable. If you see this error:
"Cannot modify header information - headers already sent"
You've probably got your session_start() code in the wrong place.

# Working with Session Data

Session data is stored in a special variable called $_SESSION. This variable acts like a suitcase, allowing you to store and retrieve information in the session. Even if you have hundreds of users simultaneously using your site, the session keeps track of the data for each particular user without you having to do anything beyond setting up the session.

Use a special syntax to create a regular variable from the session. This line does the work:

```
$counter = $_SESSION["counter"];
```

This code goes to the session variable, finds an element called “counter” (if it exists), and places the value into a new ordinary variable called $counter. This line essentially unpacks counter from the session suitcase and puts it in an ordinary variable. You can use $counter like any other variable.