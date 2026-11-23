With the next snippet of code, you display up to three different messages depending on which conditions are true. You first check to see if a visitor is on a taxonomy term archive. You then check for a specific taxonomy: genre. Then, you check if the archive page is in the blues genre.

```
<?php
/* If on a taxonomy term archive page. */
if ( is_tax() ) {
	echo 'You are viewing a term archive.';
}

/* If viewing a term archive for the album genre taxonomy. */
if ( is_tax( 'album_genre' ) ) {
	echo 'You are viewing a term archive for the genre taxonomy.';
}

/* If viewing the blues archive for the album genre taxonomy. */
if ( is_tax( 'album_genre', 'blues' ) ) {
	echo 'You are viewing the blues archive for the genre taxonomy.';
}
?>
```

# A POST TYPE AND TAXONOMY PLUGIN

Now that you covered how to use post types and taxonomies, you can put both techniques together to make a plugin based on this knowledge. The name of your plugin is Music Collection. It enables users to create new music albums and organize the albums by genre and artist. What you're doing here is putting together code you've already covered throughout this chapter.

The first step you'll take is creating a new file in your plugins directory named `boj-music-collection.php` and adding your plugin header at the top of this file.

![](bbox=[0.11, 0.65, 0.16, 0.71])

```
<?php
/*
Plugin Name: Music Collection
Plugin URI: http://example.com
Description: Keeps track of a music collection by album, artist, and genre.
Version: 0.1
Author: WROX
Author URI: http://wrox.com
*/
```

Code snippet boj-music-collection.php

The next step is to create the `music_album` post type, which was outlined in the “Registering a Post Type” section.