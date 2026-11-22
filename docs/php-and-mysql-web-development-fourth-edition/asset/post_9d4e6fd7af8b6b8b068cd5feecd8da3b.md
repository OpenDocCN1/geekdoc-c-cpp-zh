
unnecessary if birthplaces were unique, but they are not, as you can discover by issuing the following statement:

```
mysql> SELECT city, state, COUNT(*) AS count FROM president
    -> GROUP BY city, state HAVING count > 1;
+-------------+-------+-------+
| city        | state | count |
+-------------+-------+-------+
| Braintree   | MA    |     2 |
+-------------+-------+-------+
```

| city | state | count |
|------|-------|-------|
| Braintree | MA | 2 |

The function that generates the question and the set of possible responses looks like this:

```
function present_question($dbh)
{
    # issue statement to pick a president and get birthplace
    $stmt = "SELECT CONCAT('first_name, ' ', last_name) AS name,
             CONCAT(city, ', ', state) AS place
             FROM president ORDER BY RAND() LIMIT 1";
    $sth = $dbh->query($stmt);
    $row = $sth->fetch();
    $Sname = $row['name'];
    $Splace = $row['place'];

    # Construct the set of birthplace choices to present.
    # Set up the $choices array containing five birthplaces, one
    # of which is the correct response.
    $stmt = "SELECT DISTINCT CONCAT(city, ', ', state) AS place
             FROM president ORDER BY RAND() LIMIT 1";
    $sth = $dbh->query($stmt);
    $choices[] = $place; # initialise array with correct choice
    while (count($choices) < 5 && $sth->fetch())
    {
        if ($row['place'] != $place)
            $choices[] = $row['place']; # add another incorrect choice
    }
    # randomize choices, display form
    shuffle($choices);
    display_form($name, $place, $choices);
}
```

The display_form() function called by present_question() generates the quiz question using a form that displays the name of the president, a set of radio buttons that lists the possible choices, and a Submit button. This form serves the obvious purpose of presenting quiz information to the user, but it also needs to do something else: It must present the quiz information to the client, and it must arrange that when the user submits a response, the information sent back to the Web server enables the script to check whether the response is correct and redisplay the question if not.

Presenting the quiz question is a matter of displaying the president's name and the possible birthplace choices, which is straightforward enough. Arranging to check the response and possibly redisplay the question is a little trickier. It requires that we have access to the correct answer and also to all the information needed to regenerate the question. One way to do this is to use a set of hidden fields to include all the necessary information in the form. These fields become part of the form and will be returned when the user submits a response, but are not displayed for the user to see.

We'll call the hidden fields name, place, and choices to represent the president's name, correct birthplace, and the set of possible choices, respectively. The choices can be encoded as a single string already by using implode() to concatenate the values with a special delimiter character in between. (The delimiter enables us to properly break apart the string later with explode() if it becomes necessary to redisplay the question.) The display_form() function takes care of producing the form:

```
function display_form ($Name, $place, $choices)
{
    printf ('<form method="post" action="%s">\n', script_name ());
    hidden_field ('name', $Name);
    hidden_field ('place', $place);
    hidden_field ('choices', implode ('**', $choices));
    printf ('Where was %s born? <br />\n', htmlspecialchars ($Name));
    for ($i = 0; $i < $n; $i++)
    {
        radio_button ('response', $choices[$i], $choices[$i], FALSE);
        print ('<br />\n');
    }
    print ('<br />\n');
    submit_button ('submit', 'Submit');
    print ('</form>\n');
}
```

display_form() uses several helper functions to generate the form fields. The first is hidden_field(), which generates the <input> tag for a hidden field:

```
function hidden_field ($Name, $value)
{
    printf ('<input type="%s" name="%s" value="%s" />\n',
        'hidden',
        htmlspecialchars ($Name),
        htmlspecialchars ($value));
}
```

Because hidden_field() is a general-purpose routine likely to be useful in many scripts, the logical place to put it is in our library file, sampdb_pdo.php. Note that it uses htmlspecialchars() to encode both the name and value attributes of the <input> tag, in case the $name or $value variable contains special characters such as quotes.

Two other helper functions, radio_button() and submit_button(), are implemented as follows:

```
function radio_button ($name, $value, $label, $checked)
{
    printf ('<input type="%s" name="%s" value="%s" />%s\n',
        'radio',
        htmlspecialchars ($name),
        htmlspecialchars ($value),
        ($checked ? ' checked="checked"' : ''),
        htmlspecialchars ($label));
}
```

```
function submit_button ($name, $value)
{
    printf ('<input type="%s" name="%s" value="%s" />\n',
        'submit',
        htmlspecialchars ($name),
        htmlspecialchars ($value));
}
```

When the user chooses a birthplace from among the available options and submits the form, the response is returned to the Web server as the value of the response parameter. We can discover the value of response by calling script_param(), which also gives us a way to figure out whether the script is being called for the first time or whether the user is submitting a response to a previously displayed form. The parameter will not be present if this is a first-time invocation, so the main body of the script can determine what it should do based on the parameter's presence or absence:

```
$response = script_param ('response');
if (is_null ($response))    # invoked for first time
    present_question ($dbh);
else                        # user submitted response to form
    check_response ($dbh);
```

We still need to write the check_response() function that compares the user's response to the correct answer. For this, the values present in the name, place, and choices hidden fields are needed. We encoded the correct answer in the place field of the form, and the user's response will be in the response field, so to check the answer all we need to do is compare the two. Based on the result of the comparison, check_response() provides some feedback and then either generates and displays a new question, or else redisplay the same question:

```
function check_response ($dbh)
{
    $name = script_param ('name');
    $place = script_param ('place');
    $choices = script_param ('choices');

    $response = script_param ('response');

    # Is the user's response the correct birthplace?
    if ($response == $place)
    {
        print ("That is correct.<br />\n");
        printf ("%s was born in %s.<br />\n",
            htmlspecialchars ($name),
            htmlspecialchars ($place));
        print ("Try the next question:<br />\n");
        present_question ($dbh);
    }
    else
    {
        printf ("'%s' is not correct. Please try again.<br />\n",
            htmlspecialchars ($response));
        $choices = explode ('**', $choices);
        display_form ($name, $place, $choices);
    }
}
```

We're done. Add a link to pres_quiz.php to the Historical League home page, and visitors can try the quiz to test their knowledge. (You can copy index5.php from the phppapi/ush1 directory of the sampdb distribution to the ush1 directory in your Web server's document tree, naming it index.php to replace the file of that name that is there now.)

> **Hidden Fields Are Insecure**
>
> pres_quiz.php relies on hidden fields as a means of transmitting information that is needed for the next invocation of the script but that the user should not see. That's fine for a script like this, which is intended only for fun. But hidden fields should not be used for any information that the user must not ever be allowed to examine directly, because they are not secure in any sense. To see why not, install pres_quiz.php in the ush1 directory of your Web server document tree and request it from your browser. Then use the browser's View Source command to see the raw HTML for the quiz page. There you'll find the contents of the `place` hidden field that contains the correct answer for the current quiz question, exposed for anyone to see. This means it's very easy to cheat on the quiz. That's no big deal for this particular application, but the example does illustrate that hidden fields are not secure in the least. For information that really must be kept secure from the user, use some other method such as a session where information is stored on the server side.

## 9.2.3 Historical League Online Member Entry Editing

Our final PHP script, edit_member.php, is intended to enable the Historical League members to edit their own directory entries online. Using this script, members will be able to correct or update their membership information whenever they want without
