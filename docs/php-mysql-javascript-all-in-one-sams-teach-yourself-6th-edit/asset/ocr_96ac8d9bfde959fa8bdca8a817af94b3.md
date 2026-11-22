```
14:             echo "A record has been inserted.";
15:         } else {
16:             printf("Could not insert record: %s\n", mysqli_error($mysqli));
17:         }
18:
19:         mysqli_close($mysqli);
20:     }
21: ?>
```

The only changes between this script and the script in Listing 18.4 are in line 8, where the form input is sanitized to avoid SQL injection, and in line 10, where we use the sanitized string $clean_text in place of the hard-coded text string from the previous example. To sanitize the input, we use the mysqli_real_escape_string() function; this function requires that a connection has already been made, and so it is placed in this position within the else portion of the if..else statement.

Save the script as insert.php and put it in the document root of your web server. In your web browser, access the HTML form that you created. It should look something like Figure 18.1.

![](bbox=[0.09, 0.47, 0.65, 0.62])

FIGURE 18.1 The HTML form for adding a record.

Enter a string in the Text to Add field, as shown in Figure 18.2.

![](bbox=[0.09, 0.72, 0.65, 0.88])

FIGURE 18.2 Text typed in the form field.