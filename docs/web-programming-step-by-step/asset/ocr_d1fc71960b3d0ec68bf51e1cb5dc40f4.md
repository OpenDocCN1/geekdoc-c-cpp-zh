called shared.php (Example 13.70). This also gives us a chance to do error-handling with a try/catch statement.

Lastly, if there are any results, we will iterate through them dynamically building an unordered list. If there are no results, we will let the user know by displaying a message. The resulting function is shown in Example 13.67.

```
$languages = "" . implode("", ",", $_GET["languages"]) . "";
$countries_query = "SELECT DISTINCT c.name
FROM countries c
JOIN languages l ON c.code = l.country_code
WHERE c.continent = "". $_GET["continent"] . ""
AND l.language IN ($languages) AND l.official = 'T'
AND ((c.gnp * 1000000) / c.population) < 10000
OR c.life_expectancy < 70)
ORDER BY c.name";
$rows = perform_query($query);
if ($rows) { ?>
<h2>Countries that fit your preferences for your next adventure are:</h2>
<ul>
<?php foreach ($rows as $row) { ?>
<li><?= $row["name"] ?> </li>
<?php } ?>
</ul>
}
```

Example 13.67 PHP code to print recommendations

# 13.5.3 Final File Contents

The last small step we perform is to clean up the code a bit to try to move all PHP code to the top of our files, separate from any HTML output in the same file. After all the changes discussed in the preceding sections, we end up with the final four page files shown in Example 13.69 through Example 13.72. These files, plus the world.jpg image, comprise the entire finished two-page site.

```
<!DOCTYPE HTML>
<html>
<head>
<title>Developing World Adventure Recommender</title>
<link href="adventure.css" type="text/css" rel="stylesheet" />
</head>
<body>
<div class="logo">
<h1>
Developing <img src="world.jpg" alt="World" /> Adventure Recommender
</h1>
</div>
```

Example 13.68 Final content of top.html