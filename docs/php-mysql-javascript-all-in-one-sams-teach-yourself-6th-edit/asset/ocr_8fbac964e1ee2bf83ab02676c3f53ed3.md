19.2 as something like addtopic.html and put it in your web server document root so that you can follow along.

![](bbox=[0.08, 0.18, 0.68, 0.46])

FIGURE 19.1 The topic-creation form.

To create the entry in the forum_topics table, you use the values from the $_POST['topic_title'] and $_POST['topic_owner'] variables from the input form. The topic_id and topic_create_time fields will be automatically incremented or added, respectively, via the now() MySQL function.

Similarly, in the forum_posts table, you use the values of $_POST['post_text'] and $_POST['topic_owner'] from the input form, and the post_id, post_create_time, and the topic_id fields will be automatically incremented or otherwise supplied. Because you need a value for the topic_id field to be able to complete the entry in the forum_posts table, you know that this query must happen after the query to insert the record in the forum_topics table. Listing 19.3 creates the script to add these records to the table.

# LISTING 19.3 Script for Adding a Topic

```
1: <?php
2: include 'db_include.php';
3: doDB();
4:
5: //check for required fields from the form
6: if ((!$_POST['topic_title']) || (!$_POST['topic_title'])) ||
7: (!$_POST['post_text'])) {
8: header("Location: addtopic.html");
9: exit();
10: }
```