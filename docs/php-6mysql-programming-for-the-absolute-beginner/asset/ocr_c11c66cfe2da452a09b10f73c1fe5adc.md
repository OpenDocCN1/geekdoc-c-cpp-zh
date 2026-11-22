![](bbox=[0.13, 0.1, 0.72, 0.45])

# FIGURE 10.5 The listSegments.php program lists all the data and allows the user to choose a record for editing.

The code for the listSegments.php program is actually quite similar to the showAdventure.php program you saw before. It's simply cleaned up a bit to put the data in tables and has a form to call an editor when the user selects a record to modify.

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<link rel = "stylesheet"
type = "text/css"
href = "listSegments.css" />
<title>List Segments</title>
</head>
<body>
<h1>List Segments</h1>
<?php
connect();

$sql = "SELECT * FROM adventure";
```