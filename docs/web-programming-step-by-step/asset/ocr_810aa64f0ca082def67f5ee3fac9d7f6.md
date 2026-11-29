```
<p>This page has been accessed <?= hit_counter() ?> times.</p>
```

# 5.5.2 Word Definition Page

Now let's turn our attention to the page that reads and displays the word of the day. Words are stored in the file words.txt with one word, its part of speech, and its definition on each line, separated by tabs. Example 5.81 shows a portion of the file's possible contents.

```
prothalamion noun a song in celebration of a marriage
atrabilious adjective given to or marked by melancholy; GLOOMY
pyrrhic adjective costly to the point of negating benefits
```

Example 5.81 Excerpt from input file words.txt

# Initial HTML Content for Definition Page

Example 5.82 shows an initial stab at the HTML only of word.php. Referring back to Figure 5.5, the page should contain a level-1 heading describing it, two rows of six images each (the images will come from a file named vocab.jpg in the same directory as our web page), and a couple of paragraphs about the word of the day. For now we'll ignore the trickiest part, reading and displaying the word of the day, and we'll put ??? in its place.

```
<!DOCTYPE html>
<html>
<head>
<title>Word of the Day</title>
<link href="word.css" type="text/css" rel="stylesheet" />
</head>
<body>
<h1>GRE Vocab Word of the Day</h1>
<div>
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" /> <br />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" /> <br />
</div>
<p>Your word of the day is:</p>
???
</body>
</html>
```

Example 5.82 Initial version of word.php

# Improving Page Contents with PHP

The code is suboptimal in several ways. For one, it has twelve redundant img tags in a row; we could better represent this repetition with a for loop: