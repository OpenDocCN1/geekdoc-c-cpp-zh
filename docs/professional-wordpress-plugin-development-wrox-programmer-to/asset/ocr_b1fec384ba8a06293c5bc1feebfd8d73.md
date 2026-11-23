Now that the meta box has been created, you need to create the function to display meta box content.

```
```php
<?php
function boj_mbe_image_function( $post ) {
    //retrieve the metadata value if it exists
    $boj_mbe_image = get_post_meta( $post->ID, '_boj_mbe_image', true );
    ?>
    <input id="boj_mbe_image" type="text" size="75"
    name="boj_mbe_image" value="<?php echo esc_url( $boj_mbe_image ); ?>" />
    <input id="upload_image_button" type="button"
    values="Media Library Image" class="button-secondary" />
    <br /> Enter an image URL or use an image from the Media Library
    <?php
    }
    ?>
```
```

The first step is to load the metadata value if it exists to the $boj_mbe_image variable. If this meta value has not been saved, it will be empty. Next display the text form field to enter and display the image URL. You also create a button that enables the user to select an image from the Media Library, as shown in Figure 4-9.

![](bbox=[0.13, 0.41, 0.66, 0.5])

# FIGURE 4-9

Now call the save_post action hook to execute your custom boj_mbe_image_save_meta() function to save the meta box data.

```
```php
<?php
//hook to save the meta box data
add_action( 'save_post', 'boj_mbe_image_save_meta' );
function boj_mbe_image_save_meta( $post_id ) {
    //verify the metadata is set
    if ( isset( $_POST['boj_mbe_image'] ) ) {
        //save the metadata
        update_post_meta( $post_id, '_boj_mbe_image',
        esc_url_raw( $_POST['boj_mbe_image'] ) );
    }
}
?>
```
```