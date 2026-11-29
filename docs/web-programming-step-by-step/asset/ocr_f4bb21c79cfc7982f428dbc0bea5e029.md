submit, compute its MD5 hash, and see whether this matches the MD5 hash we have stored in the database. If they match, they must have come from the same original plain text password, so access is granted. Now if an attacker ever steals the contents of our database, all he/she will get are the gibberish MD5 hashes, which won't make it easy for the attacker to figure out the original passwords.

In our prior examples we have mentioned a simpsons database with a students table containing user name and password information. The passwords were stored as plain text strings. Let's revise this table so that it instead stores MD5 hashed versions of the same password strings. When a new user signs up, rather than adding something like (123, "Bart", "bart@fox.com", "bartman"), we'd add (123, "Bart", "bart@fox.com", md5("bartman")). Table 15.9 shows the new database table.

| id | name | email | password |
|---|---|---|---|
| 123 | Bart | bart@fox.com | ~~bartman~~ 9e671a46de6767878903fb4fce8cd56d0 |
| 456 | Milhouse | milhouse@fox.com | ~~fallout~~ fd1f9b752d7093224422fdb6ac5662f6 |
| 888 | Lisa | lisa@fox.com | ~~vegan~~ 792fec82e3a0dcee1817f9dbfaf15333 |

# Table 15.9 Revised students table with password hashes

Example 15.33 shows the hypothetical PHP code to check password correctness in the above table. The code calls the md5 function on the password submitted by the user and sees whether it matches the MD5 hash stored as the password in the database table row.

```
# Returns TRUE if given password is correct password for given name.
# Uses MD5 hashed versions of passwords rather than plain text.
function is_password_correct($name, $password) {
    $db = new PDO("mysql:host=localhost;dbname=simpsons", "homer", "d0ughnut");
    $name = $db->quote($name);
    $rows = $db->query("SELECT password FROM students WHERE name = $name");
    $submitted_pw_hash = md5($password);
    if ($rows) {
        foreach ($rows as $row) { # only one row should match
            if ($submitted_pw_hash == $row["password"]) {
                return TRUE;
            }
        }
    }
    return FALSE; # user not found, or wrong password
}
```

# Example 15.33 Revised function to check password correctness

# Self-Check

+   18. What coding mistake leaves a web site open to SQL injection attacks?
+   19. What kinds of damage can an attacker perform when making an SQL injection attack?
+   20. How do server-side libraries such as PDO help you prevent SQL injection?
+   21. What is a prepared statement, and how does it make a site more resilient against SQL injection attacks? How is it better than other features provided to avoid SQL injection?
+   22. What is the relationship between database access permissions and vulnerability to SQL injection attacks? How can such permissions be altered to reduce the risk of such attacks?