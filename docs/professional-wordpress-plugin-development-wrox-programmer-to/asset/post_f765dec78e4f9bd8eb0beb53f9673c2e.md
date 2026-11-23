
wp_unschedule_event( $timestamp, 'boj_comment_cron_hook' );

})

?>
```

This plugin adds two setting fields to the Discussion settings page in WordPress, as shown in Figure 13-4. One field is a select form field to set what type of comments to delete. The second field is a text form field to set how old a comment should be before it is deleted.

![](img/faa0d738571cb7845db4182d73d9a51c_418_0.png)

```php
<?php
function boj_cron_comment_type() {
    // load the 'boj_comments' option from the database
    $options = get_option( 'boj_cron_comment_options' );
    $boj_comments = $options['boj_comments'];

    //display the option select field
    echo '<select name="boj_cron_comment_options[boj_comments]">'; 
    echo '<option value="" ' .
    selected( $boj_comments, '', false ) . '>None</option>';
    echo '<option value="spam" ' .
    selected( $boj_comments, 'spam', false ) .
    '>Spam Comments</option>';
    echo '<option value="moderated" ' .
    selected( $boj_comments, 'moderated', false ) .
    '>Moderated Comments</option>';
    echo '<option value="both" ' .
    selected( $boj_comments, 'both', false ) . '>Both</option>';
    echo '</select>';
}
?>
```

The first form field is a select field. Use the selected() function to compare the option value saved in WordPress to the option value, and if identical, set the option value to selected. The next field is the text form field.

```php
<?php
function boj_cron_days_old() {
    // load the 'boj_days_old' option from the database
    $options = get_option( 'boj_cron_comment_options' );
    $boj_days_old = ( $options['boj_days_old'] ) ?
    absint( $options['boj_days_old'] ) : 30;

    //display the option text field
    echo '<input type="text"
    name="boj_cron_comment_options[boj_days_old]"
    value="' . esc_attr( $boj_days_old ) . '" size="3" /> Days';
}
?>
```

To set the $boj_days_old variable, use a PHP ternary operator. If the value exists, it will be used, and if no value exists (that is, the plugin was just installed) the default value of 30 will be used.

Now that the setting fields are in place, you need to create the custom action hook and function to delete the comments.

```php
<?php
//create the custom hook for cron scheduling
add_action( 'boj_comment_cron_hook', 'boj_cron_delete_comments' );

function boj_cron_delete_comments() {
    global $wpdb;

    $options = get_option( 'boj_cron_comment_options' );
    $boj_comments = $options['boj_comments'];
    $boj_days_old = ( $options['boj_days_old'] ) ?
    $options['boj_days_old'] : 30;

    //verify option is enabled
    if ( $boj_comments ) {

    if ( $boj_comments == "spam" ) {
    $boj_comment_status = "spam";
    } elseif ( $boj_comments == "moderated" ) {
    $boj_comment_status = "0";
    }

    $sql = " DELETE FROM $wpdb->comments
    WHERE ( comment_approved = '$boj_comment_status' )
    AND DATEDIFF( now(), comment_date ) > %d ";

    if ( $boj_comments == "both" ) {
    $sql = " DELETE FROM $wpdb->comments
    WHERE ( comment_approved = 'spam'
    OR comment_approved = '0' )
    AND DATEDIFF( now(), comment_date ) > %d ";
    }

    $wpdb->query( $wpdb->prepare( $sql, $boj_days_old ) );
    }
}
?>
```

First, the plugin loads both option values into the two variables: $boj_comments and $boj_days_old. If the variable $boj_comments has a value, you know the plugin settings have been enabled by the user. Next, you need to build the query that will delete the comments based on the settings saved by the user. The query also uses the DATEDIFF MySQL function to verify the comment is older than the number of days set by the user. After the query has been generated, it is executed using the query() and prepare() functions of the wpdb class.

When configured you can easily set which comments to delete and how old they must be before they are deleted. The cron job is scheduled to run daily to check for comments to delete.

Now review the full plugin code.

![](img/faa0d738571cb7845db4182d73d9a51c_420_0.png)

```php
<?php
/*
Plugin Name: Delete Comments on a Schedule
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: Deletes spam and moderated comments older than days set
Version: 1.0
Author: Brad Williams
Author URI: http://wrox.com
License: GPLv2
*/

//create the custom hook for cron scheduling
add_action( 'boj_comment_cron_hook', 'boj_cron_delete_comments' );

function boj_cron_delete_comments() {
	global $wpdb;

	$options = get_option( 'boj_cron_comment_options' );
	$boj_comments = $options['boj_comments'];
	$boj_days_old = ( $options['boj_days_old'] ) ?
	absint( $options['boj_days_old'] ) : 30;

	//verify option is enabled
	if ( $boj_comments ) {

		if ( $boj_comments == "spam" ) {
			$boj_comment_status = 'spam';
		} elseif ( $boj_comments == "moderated" ) {
			$boj_comment_status = '0';
		}

		$sql = " DELETE FROM $wpdb->comments
		WHERE ( comment_approved = '$boj_comment_status' )
		AND DATEDIFF( now(), comment_date ) > %d ";

		if ( $boj_comments == "both" ) {
			$sql = " DELETE FROM $wpdb->comments
			WHERE ( comment_approved = 'spam'
			OR comment_approved = '0' )
			AND DATEDIFF( now(), comment_date ) > %d ";
		}
		$wpdb->query( $wpdb->prepare( $sql, $boj_days_old ) );
	}
}
add_action( 'admin_init', 'boj_cron_comment_init' );
function boj_cron_comment_init(){
    //register the options in the Settings API
    register_setting(
        'discussion',
        'boj_cron_comment_options'
    );
    //register the select field in the Settings API
    add_settings_field(
        'boj_cron_comment_type_field',
        'Select Comments to Delete',
        'boj_cron_comment_type',
        'discussion',
        'default'
    );
    //register the text field in the Settings API
    add_settings_field(
        'boj_days_old_field',
        'Delete Comments Older Than',
        'boj_cron_days_old',
        'discussion',
        'default'
    );
    //load the option value
    $Options = get_option( 'boj_cron_comment_options' );
    $boj_comments = $Options['boj_comments'];
    // if the option is enabled and
    // not already scheduled lets schedule it
    if ( !$boj_comments &&
        !wp_next_scheduled( 'boj_comment_cron_hook' ) ) {
        //schedule the event to run daily
        wp_schedule_event( time(), 'daily', 'boj_comment_cron_hook' );
    } elseif ( $boj_comments &&
        !wp_next_scheduled( 'boj_comment_cron_hook' ) ) {
        //get time of next scheduled run
        $timestamp = wp_next_scheduled( 'boj_comment_cron_hook' );
        //unschedule custom action hook
        wp_unschedule_event( $timestamp, 'boj_comment_cron_hook' );
    }
}

function boj_cron_comment_type() {
    // load the 'boj_comments' option from the database
    $Options = get_option( 'boj_cron_comment_options' );
    $boj_comments = $Options['boj_comments'];

    //display the option select field
    echo '<select name="boj_cron_comment_options[boj_comments]">';
    echo '<option value="" .
        selected( $boj_comments, '', false ) . '>None</option>';
    echo '<option value="spam" .
        selected( $boj_comments, 'spam', false ) .
        '>Spam Comments</option>';
    echo '<option value="moderated" .
        selected( $boj_comments, 'moderated', false ) .
        '>Moderated Comments</option>';
    echo '<option value="both" .
        selected( $boj_comments, 'both', false ) . '>Both</option>';
    echo '</select>';
}

function boj_cron_days_old() {
    // load the 'boj_days_old' option from the database
    $Options = get_option( 'boj_cron_comment_options' );
    $boj_days_old = ( $Options['boj_days_old'] ) ?
        absint( $Options['boj_days_old'] ) : 30;

    //display the option text field
    echo '<input type="text"
        name="boj_cron_comment_options[boj_days_old]"
        value="' . esc_attr( $boj_days_old ) . '" size="3" /> Days';
}
?>

Code snippet boj-delete-comments.php

## SUMMARY

Cron is a powerful tool that opens up a lot of interesting possibilities for plugin developers.
Understanding how cron works, and optimizing cron to work properly, can give your plugins a more
advanced feature set and help take your plugin to the next level!
