```
/* Get the count of the published posts. */
$count = $all_posts->publish;

/* Prepare an array of messages. */
$boj_messages = array(
	'video' => _n_noop( 'You have %s video.', 'You have %s videos.' ),
	'music' => _n_noop( 'You have %s music file.', 'You have %s music files.' )
);

/* Get the message for the custom post type given. */
$boj_message = $boj_messages[$post_type];

/* Print the message for the custom post type given and its count. */
printf( _n(
	$boj_message['singular'],
	$boj_message['plural'],
	$count
), $count );
?>
```

The function used the __n_noop() function to build the array of messages, but it used the __n() function to display the translated message. This enabled you to translate only the message needed at the moment instead of each message.

# The __nx_noop() Function

__nx_noop() combines the __n_noop() function and the _x() function to enable setting up text for later translation and providing a context for translators on how the text is used in the plugin. It works the same as __n_noop() by adding the text to translation files but not translating it when used in PHP.

Building off the previous example of showing the number of posts published by type, you can use the __nx_noop() function to add a context.

```
<?php
function boj_count_posts_of_custom_types( $post_type = 'video' ) {
	/* Get a count of all posts of the given post type. */
	$all_posts = wp_count_posts( $post_type );

	/* Get the count of the published posts. */
	$count = $all_posts->publish;

	/* Prepare an array of messages. */
	$boj_messages = array(
		'video' => __nx_noop(
			'%s video',
			'%s videos',
			'post count'
		),

```