```
body {
    font-family: "Helvetica", sans-serif;
    font-size: 14px;
    margin-left: auto;
    margin-right: auto;
    width: 60%;
}
h1 {
    margin: 0em;
    text-align: center;
}
.logo {
    height: 75px;
    margin-left: auto;
    margin-right: auto;
    width: 80%;
}
.logo img {
    height: 63px;
    vertical-align: middle;
    width: 69px;
}
```

# Example 13.71 Final contents of adventure.css

```
<?php
include("top.html");
include("shared.php");
$languages = "" . implode("'", "", $_GET["languages"]) . "'";
$countries_query = "SELECT DISTINCT c.name
    FROM countries c
    JOIN languages l ON c.code = l.country_code
    WHERE c.continent = '" . $_GET["continent"] . "'
    AND l.language IN ($languages)
    AND l.official = 'T'
    AND ((c.gnp * 1000000) / c.population) < 10000
    OR c.life_expectancy < 70)
    ORDER BY c.name";
$rows = perform_query($countries_query);
if ($rows) { ?>
<h2>Countries that fit your preferences for your next adventure are:</h2>
<ul>
<?php foreach ($rows as $row) { ?>
<li><?= $row["name"] ?></li>
<?php } ?>
</ul>
<?php } else { ?>
<p>Sorry, there were no countries matching your preferences.</p>
<?php } ?>
</body>
</html>
```

# Example 13.72 Final contents of recommendations.php