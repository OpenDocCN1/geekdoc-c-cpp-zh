```
}
$nodes = $xpath->query($query);
return $nodes;
}
?>
```

+   1. The output file name should not conflict with other topic file names. If it does, change it.

+   2. If Firefox is in your path, this line opens the output file. Change this as necessary for your environment.

+   3. Find the first heading tag. This script will not find tags greater than <h3>.

+   4. Use the first heading as the value in an associative array. If no heading is found, set the value to an empty string. Use the file name as the key.

+   5. Iterate over the files once again in order to compare the title text with the heading text.

+   6. Perform a comparison between the heading and the <title> only if there is a <title>. If there is no <title>, there is no cause for confusion.

+   7. Strip white space from the header and title, so an accurate comparison can be made.

+   8. If there is no match, capture the file name and record the difference. If there are no discrepancies at all, the output page will display only the page header, Title & Header Differences.

After running this script and loading the output file into a browser, you should see something like Example 11.3.

# Example 11.3 – Sample output from Example 11.2

Title & Header Differences

Mismatch in about.css.controls.html