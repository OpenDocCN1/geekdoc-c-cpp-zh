
## 14.4.2 User Login Page

The page allowing the user to log in and out, user.php, begins as a simple login form. We remember to include the top and bottom common content files, and between them we place a form asking for the user's name and password. The form will submit to another page on the server named login.php that we'll write next.

```php
<?php include("top.php"); ?>
<h2>Log in</h2>
<form id="login" action="login.php" method="post">
<dl>
<dt>Name</dt> <dd><input type="text" name="name" /></dd>
<dt>Password</dt> <dd><input type="password" name="password" /></dd>
<dt></dt> <dd><input type="submit" value="Log in" /></dd>
</dl>
</form>
<?php include("bottom.php"); ?>
```

### Example 14.20 Initial contents of user.php

The login.php file will not output any HTML content like the other files do. Its job will be to verify whether the user has supplied a valid user name and password. To start to think about how to do this, we'll need to know about the structure of the database being used in this example.

The MySQL database in this example is named simpsons and consists of four tables named courses, grades, students, and teachers. Table 14.5 shows the tables and columns in the database. Of particular interest for emails is the students table, with columns name and password.

| id | name | email | password |
|---|---|---|---|
| 123 | Bart | bart@fox.com | bartman |
| 456 | Milhouse | milhouse@fox.com | fallout |
| 888 | Lisa | lisa@fox.com | vegan |

| id | name |
|---|---|
| 1234 | Krabappel |
| 5678 | Hoover |
| 9012 | Skinner |

| id | name | teacher_id |
|---|---|---|
| 10001 | Comp Sci 142 | 1234 |
| 10002 | Comp Sci 123 | 5678 |
| 10003 | Comp Sci 154 | 9012 |

| student_id | course_id | grade |
|---|---|---|
| 123 | 10001 | B- |
| 123 | 10002 | C |
| 456 | 10001 | B+ |

### Table 14.5 simpsons database tables

To implement the login.php and verify that users are logging in properly, we'll need to query the database for the correct password for the given user, and check whether the database password matches the password submitted by the user through the web form. To make the code simple elsewhere, let's write a function that takes a student's name and password as supplied from the HTML form and returns TRUE if the password is correct. If the password is incorrect or the user is not found in the database, the function returns FALSE.

### Example 14.21 Function for checking password correctness

```php
# Returns TRUE if given password is correct password for given name
function is_password_correct($name, $password) {
    $db = new PDO("mysql:host=localhost;dbname=simpsons", "homer", "doughnut");
    $name = $db->quote($name);
    $rows = $db->query("SELECT password FROM students WHERE name = $name");
    if ($rows) {
        foreach ($rows as $row) {
            # only one row should match
            if ($password == $row["password"]) {
                return TRUE;
            }
        }
    }
    return FALSE; # user not found, or wrong password
}
```

Our new password checking function can be used to implement login.php. But what should we do if the password is correct? We want to "remember" that the user is logged in now. This is where sessions come in. Sessions are great for remembering state like user login information. In this case, if the password is correct, let's remember the login by storing the student's name as a session variable.

### Example 14.22 Initial contents of login.php

```php
<?php
include("top.php");
$name = $_POST["name"];
$password = $_POST["password"];
if (is_password_correct($name, $password)) {
    session_start();
    $_SESSION["name"] = $name; # start session, remember user name
    ?>
    <p>Login successful! Welcome back, <?= $name ?>.</p>
    <?php
} else {
    ?>
    <p>Sorry, incorrect user name or password.</p>
    <?php
}
include("bottom.php");
?>
```

## 14.4.3 Grades and Teachers Pages

Now that users are able to start login sessions, let's write the code for displaying the student's grades and teachers. The desired appearance of the grades page is shown in Figure 14.8. The page contains the standard common top/bottom areas along with a table of grades in the middle.

## Springfield Elementary Web Site

### Grades for Bart:

| Course Name | Grade |
|---|---|
| Computer Science 142 | B- |
| Computer Science 143 | C |

### Figure 14.8 Desired grades page appearance

To display the grades, we will need to come up with an SQL query to find all of the grades for a given student by name. Looking at the simpsons database tables from Table 14.5, the relevant data in this case is found in the students table and the grades table. If we have the student's name, we would join the students and grades tables by student ID number, then filter down to only the rows matching the particular student name of interest. Since the grades table stores only course ID numbers and not course names, we also need to join with the courses table to get the course name to display on the page.

### Example 14.23 Database query function for grades

```php
# Returns all grades for the given student, as an associative array.
function get_grades($name) {
    $db = new PDO("mysql:host=localhost;dbname=simpsons", "homer", "doughnut");
    $name = $db->quote($name);
    return $db->query("SELECT g.grade AS grade, c.name AS name
        FROM grades g
        JOIN students s ON g.student_id = s.id
        JOIN courses c ON c.id = g.course_id
        WHERE s.name = $name");
}
```

The grades PHP page can call this function and display the rows returned in an HTML table. Notice that the page must call the session_start function at the start of the code, in order for PHP to load up the previous session data and put it into the $_SESSION global array. The columns of data returned by the PDO query can be accessed by their names, "name" and "grade".

### Example 14.24 Initial contents of grades.php

```php
<?php
session_start();
include("top.php");
?>
<h2>Grades for <?= $_SESSION["name"] ?>:</h2>
<table id="gradestable">
<tr><th>Course Name</th><th>Grade</th></tr>
<?php foreach (get_grades($_SESSION["name"]) as $row) { ?>
<tr>
<td> <?= $row["name"] ?> </td>
<td> <?= $row["grade"] ?> </td>
</tr>
<?php } ?>
</table>
<?php include("bottom.php"); ?>
```

The page listing the student's teachers follows a similar pattern. The database query is actually trickier in this case, because in order to list all of the teachers a given student has had for a course, we must join together several tables. The only way to figure out what teachers a student has had is to work backwards from the list of courses the student has had, because each course record stores a teacher_id number for the teacher that taught the course. So we will need to join the students to the grades to the courses, and then join the course to the teachers table to get the name of the teacher of each course. Example 14.25 shows the code for a PHP function that performs this query.

### Example 14.25 Database query function for teachers

```php
# Returns all teachers the given student has had, as an associative array.
function get_teachers($name) {
$db = new PDO("mysql:host=localhost;dbname=simpsons", "homer", "doughnut");
$name = $db->quote($name);
return $db->query("SELECT DISTINCT t.name AS teachername
FROM grades g
JOIN students s ON g.student_id = s.id
JOIN courses c ON c.id = g.course_id
JOIN teachers t ON t.id = c.teacher_id
WHERE s.name = $name");
}
```

The initial code to use this function is found in Example 14.26. The code loops over the teachers in the database for the given student and places each teacher's name into the page as a list item (li) within a bulleted list (ul).
