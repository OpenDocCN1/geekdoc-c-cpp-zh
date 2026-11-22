All text items within the under ID will now be changed from underlined to line-through. To help make this clearer, the following example combines these two statements into a working HTML page (see Figure 2-4):

```
<html>
<head>
<style>
#under { text-decoration:underline; }
</style>
</head>
<title>Hello World</title>
<body>
<div id="under"><h1>How are you?</h1></div>
<div id="under">A second line.</div>
<div id="under">And a third.</div>
<script>
document.getElementById('under').style.textDecoration =
'line-through';
</script>
</body>
</html>
```

Straight away you can see from the figure that the “How are you” text has been changed to line-through, but take a look at the two lines underneath; they are both still underlined. The reason for this is that the same ID name was used multiple times, but JavaScript acted only on the first instance.

CSS may have allowed the use of an ID as if it were a class (which applies to a group of elements, rather than just one), but JavaScript certainly doesn’t; as soon as it finishes modifying the first instance it stops because it assumes the job is done. Therefore, the two lines following are not changed by the script.

This serves to illustrate a problem a beginner to CSS may encounter: some styles you apply may seem to work, but it’s only as a side effect of how the browser implements them. In this case it reminds you to always use an ID for identifying a single element and a class for multiple ones.

By the way, modifying a class attribute can be done from JavaScript but it requires stepping through the elements in a document to locate each occurrence and then changing it.

# Figure 2-4 Using JavaScript to change an attribute from underline to line-through

![](bbox=[0.3, 0.72, 0.8, 0.92])