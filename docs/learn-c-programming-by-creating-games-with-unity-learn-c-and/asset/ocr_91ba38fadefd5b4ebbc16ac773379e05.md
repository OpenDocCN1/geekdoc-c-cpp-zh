```
$database="mydatabase";
$User="user1";
$password = "mypassword";
$Error = "Cant connect";
$con = mysqli_connect($Host,$User,$password);
mysqli_select_db($con, $database) or die("Unableto connect to
database");
}
?>
```

In the previous code snippet:

We create a function called connect that will perform a connection to the
database of our choice.
We declare variables that will be used to establish a connection with the
database (note that each variable starts with the $ sign in PHP).
this variable defines the address of the host or the server that we would
like to connect to; in our case, we will use the server where the PHP script
is stored; this is usually referred as the
this variable refers to the database that we want to access; we will see,
later in this chapter, how to set-up this database along with users that can
access it.
this refers to the user we have defined for this database.

Note that several users can be granted access to a database, all with
different levels of permissions. It is usually a good idea to define at least
two levels of permissions; for example, one user with read-only and
another user with read and write

this refers to the password defined for the user (s) stated above.