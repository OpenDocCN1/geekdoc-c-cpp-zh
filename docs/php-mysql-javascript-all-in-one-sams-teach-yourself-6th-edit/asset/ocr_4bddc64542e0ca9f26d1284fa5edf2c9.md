```
<style type="text/css">
table {
    border: 1px solid black;
    border-collapse: collapse;
}
th {
    border: 1px solid black;
    padding: 6px;
    font-weight: bold;
    background: #ccc;
}
td {
    border: 1px solid black;
    padding: 6px;
}
.num_posts_col { text-align: center; }
</style>
<head>
<body>
<h1>Topics in My Forum</h1>
<?php echo $display_block; ?>
<p>Would you like to <a href="addtopic.html">add a topic</a>?</p>
</body>
</html>
```

Lines 6-11 show the first of the database queries, and this particular one selects all the topic information in order by descending date. In other words, these lines gather the data in such a way that the topic that was created most recently will appear at the top of the list. In the query, notice the use of the date_format() function to create a much nicer date display than the raw value stored in the database.

Line 13 checks for the presence of any records returned by the query. If no records are returned, and thus no topics are in the table, you want to tell the user. Line 15 creates this message. At this point, if no topics existed, the script would break out of the if...else construct and be over with; the next action would occur at line 63, which is the start of the static HTML. If the script ended here, the message in line 15 would be printed in line 87.

If you have topics in your forum_topics table, however, the script continues at line 16. At line 18, a block of text is assigned to the $display_block variable, containing the beginnings of an HTML table. Lines 19-23 set up a table with two columns: one for the title and one for the number of posts. At line 26, you begin to loop through the results of the original query.

The while loop in line 26 says that while there are elements to be extracted from the resultset, extract each row as an array called $topic_info and use the field names as the array element to assign the value to a new variable. So, the first element the script tries to extract is the topic_id field, on line 27. It assigns the value of $topic_info['topic_id'] to the $topic_id variable,