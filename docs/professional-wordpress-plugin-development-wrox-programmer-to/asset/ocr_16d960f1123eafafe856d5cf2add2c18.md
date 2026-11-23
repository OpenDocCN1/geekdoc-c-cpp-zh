```
// first, look for a cached result
if ( false == $cache = get_transient( BOJ_TI_KEY ) )
    return $cache[$info];

// no cache? Then get fresh value
$fresh = boj_ti_ask_twitter();

// Default cache life span is 1 hour (3600 seconds)
$cache = 3600;

// If Twitter query unsuccessful, store dummy values for 5 minutes
if( $fresh ==== false ) {
    $fresh = array(
        'followers' => 0,
        'last_tweet' => '',
    );
    $cache = 60*5;
}

// Store transient
set_transient( BOJ_TI_KEY, $fresh, 60*5 );

// Return fresh info
return $fresh[$info];
}

// Echo number of followers
function boj_ti_followers() {
    $num = boj_ti_get_infos( 'followers' );
    echo "<p>I have $num followers on Twitter!</p>";
}

// Echo last tweet
function boj_ti_last_tweet() {
    $tweet = boj_ti_get_infos( 'last_tweet' );
    echo "<p>My last tweet: $tweet</p>";
}

// Register custom actions
add_action( 'boj_ti_followers', 'boj_ti_followers' );
add_action( 'boj_ti_last_tweet', 'boj_ti_last_tweet' );

?>
```

# Code snippet plugin_boj_twitter_info.php

In this plugin, the function boj_ti_ask_twitter() sends a GET request against Twitter's API, makes sure the result is JSON, decodes it, and returns an array of follower count and last tweet.

The function boj_ti_get_infos() makes good use of the Transient API as covered in Chapter 7, "Plugin Settings," to avoid hammering Twitter for constantly fresh results. Notice how it also caches dummy results for a shorter time when the API returns an error. It is good practice to cover all possible results when dealing with third-party providers you have no control over.