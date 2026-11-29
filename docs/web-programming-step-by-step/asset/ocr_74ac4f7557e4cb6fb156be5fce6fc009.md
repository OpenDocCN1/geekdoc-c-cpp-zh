account, you can use session variables to remember the user name the user chose, but also create a new record in your Users database table so that the user name doesn't disappear after the session.

Sometimes you want to immediately discard a session rather than waiting for it to time out, such as if the session is remembering login information and the user indicates that he/she wants to log out. To get rid of a session, call session_destroy to discard any data associated with the session. If you want to get rid of the session and immediately begin a new session for some reason, you must tell PHP to regenerate a new session ID. Example 14.13 demonstrates the process.

```
session_destroy();      # delete current session
session_regenerate_id(TRUE); # reset to a new session ID for future sessions
session_start();        # start new session
```

# Example 14.13 Destroying a session and starting a new one

# Example Page: Power Animals

Let's look at an example page that uses session variables to randomly assign the visitor a "power animal" from a list of animals, and also tracks the number of times the user has visited the page. Once the user has been assigned his/her random power animal, that animal should stay associated with that user for the rest of the session. Each time the page is reloaded, the site should tell the user how many times he/she has visited the page.

We'll store the user's power animal and number of page views as session variables named "poweranimal" and "views" in the $_SESSIONS global array. After telling PHP to start a session by calling session_start, we'll check whether these session variables are set. If not, we know that this is the user's first visit to the page, so we'll initialize the variables by choosing a random animal and setting the number of page views to 1. If the user has visited the page before, the session variables will already be set, so we don't need to choose a random power animal. We can just use the power animal already chosen on a previous page view for that user, and increment the user's number of page views by 1. Example 14.14 shows this PHP code.

```
<?php
$animals = array("beetle", "llama", "octopus", "rabbit", "squirrel", "yak");
session_start();

# check whether the user has ever visited the page before in this session
if (!isset($_SESSION["poweranimal"]) || !isset($_SESSION["views"])) {
  # new user; set up session data, choose random power animal
  $SESSION["poweranimal"] = $animals[rand(0, count($animals) - 1)];
  $SESSION["views"] = 1;
} else {
  $_SESSION["views"]++; # returning user
}
?>
```

# Example 14.14 Power animal page, initial PHP code

The HTML content to use this PHP code would appear in the same file, immediately below the PHP code to manage the session. We will insert the session variables' values into the HTML content using PHP expression blocks. The power animal's name will be printed and also used as the base for displaying images for each animal. (Assume that we have already set up files such as beet.png, rabbit.png, llama.png, and so on in the same folder as our PHP files.) The first time the user visits the