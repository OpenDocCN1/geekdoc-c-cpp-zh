```
//print out song
for ($verse = 1; $verse <= 4; $verse++)(
    print <<<HERE
<p>
This old man, He played $verse <br />
He played knick-knack $place[$verse] <br />
...with a knick, knack, paddy-whack <br />
give a dog a bone <br />
This old man came rolling home
</p>
HERE;
} // end for loop
?>
</body>
</html>
```

This improved version takes advantage of the fact that the only things that change from verse to verse are the verse number and the place where the old man plays paddy-whack (whatever that means). Organizing the places into an array greatly simplifies writing out the song lyrics.

# Building the place Array

I notice that each place is a string value associated with some number. I use the array() directive to preload the $place array with appropriate values. Zero has no corresponding place, so I simply left the 0 element blank.

```
$place = array(
    "",
    "on my thumb",
    "on my shoe",
    "on my knee",
    "on a door");
```

Like most places in PHP, carriage returns don't matter when you're writing the source code. I put each place on a separate line, just because it looked neater that way. Commas do matter. Don't forget them, or the code will either crash or combine elements in a way you don't expect.