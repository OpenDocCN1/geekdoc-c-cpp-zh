```
$stmt = 'SELECT event_id, date, category
FROM grade_event ORDER BY event_id';
$sth = $dbh->query($stmt);
while ($row = $sth->fetch()) {
    print ('<tr>\n');
    $url = sprintf('?%s=action%&event_id=%d',
    $script_name,
    display_cell('td',
    '<a href="%s">%s</a>',
    $url[$event_id']);
    display_cell('td', $row['date']);
    display_cell('td', $row['category']);
    print ("</tr>\n");
}
# Add one more link for creating a new event
print ('<tr align="center">\n');
$url = sprintf('?%s=action%&',
$script_name,
display_cell('td colspan="3"',
'<a href="%s">Create New Event</a>',
$url);
print ("</tr>\n");
print ("</table>\n");
}
```

The URLs for the hyperlinks that re-invoke score_entry.php are constructed using script_name(), a function that figures out the script's own pathname. script_name() is useful because it enables you to avoid hardwiring the name of the script into the code. (If you write the name literally, the script will break if you rename it.) script_name() can be found in the sampdb pdo.php file.

script_name() is somewhat similar to script_param() in that it accesses a PHP superglobal array. However, it uses a different array because the script name is part of the information supplied by the Web server, not as part of the input parameters:

```
function script_name ()
{
    return ($_SERVER['SCRIPT_NAME']);
}
```