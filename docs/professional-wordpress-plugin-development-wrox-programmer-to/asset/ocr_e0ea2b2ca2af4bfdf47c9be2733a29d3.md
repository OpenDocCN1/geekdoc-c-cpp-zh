```
<?php
function boj_dashboard_example_setup() {
    //check if option is set before saving
    if ( isset( $_POST['boj_rss_feed'] ) ) {
        //retrieve the option value from the form
        $boj_rss_feed = esc_url_raw( $_POST['boj_rss_feed'] );
        //save the value as an option
        update_option( 'boj_dashboard_widget_rss', $boj_rss_feed );
    }

    //load the saved feed if it exists
    $boj_rss_feed = get_option( 'boj_dashboard_widget_rss' );
    ?>
    <label for="*">
        RSS Feed URL: <input type="text" name="boj_rss_feed" id="boj_rss_feed"
        value="<?php echo esc_url( $boj_rss_feed ); ?>" size="50" />
    </label>
    <?php
}
?>
```

The first task the function handles is saving the widget option. You should always check to verify the POST value exists prior to saving it using `isset()` PHP function. Next you set the value of `$_POST['boj_rss_feed']` to the `$boj_rss_feed` variable. Notice how the POST value is escaped using `esc_url_raw()`. This verifies the value is a properly formatted URL and free from any illegal characters prior to saving the data. Finally, the widget option is saved using `update_option()`.

Now that the widget option is saved, you need to display the widget form field so that your users can enter in the RSS feed URL they want displayed. First, retrieve the widget option from the database if it exists, so you can display it in the form field. Next create a simple text input named `boj_rss_feed`. Notice the value is set to `$boj_rss_feed`, which is storing the RSS feed URL value entered by the user.

You now have a custom dashboard widget that stores a custom RSS feed URL and displays the latest two posts to the user, as shown in Figure 4-7!

![](bbox=[0.15, 0.73, 0.73, 0.88])

FIGURE 4-7