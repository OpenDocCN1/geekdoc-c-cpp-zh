```
Author: Brad Williams
Author URI: http://wrox.com
License: GPLv2
*/
```

```
add_action( 'admin_init', 'boj_mbe_image_create' );

function boj_mbe_image_create() {
    //create a custom meta box
    add_meta_box( 'boj-meta-image', 'Set Image', 'boj_mbe_image_function', 'post',
        'normal', 'high' );
}
```

```
function boj_mbe_image_function( $post ) {
    //retrieve the metadata value if it exists
    $boj_mbe_image = get_post_meta( $post->ID, '_boj_mbe_image', true );
    ?>
    Image <input id="boj_mbe_image" type="text" size="75" name="boj_mbe_image"
        value="<?php echo esc_url( $boj_mbe_image ); ?>" />
    <input id="upload_image_button" type="button" value="Media Library Image" class="button-secondary" />
    <p>Enter an image URL or use an image from the Media Library</p>
    <?php
}
```

```
//script actions with page detection
add_action( 'admin_print_scripts-post.php', 'boj_mbe_image_admin_scripts' );
add_action( 'admin_print_scripts-post-new.php', 'boj_mbe_image_admin_scripts' );

function boj_mbe_image_admin_scripts() {
    wp_enqueue_script( 'boj-meta-image-upload',
        plugins_url( '/boj-meta-box/boj-meta-image.js' ),
        array( 'jquery', 'media-upload', 'thickbox' ) );
}
```

```
//style actions with page detection
add_action( 'admin_print_styles-post.php', 'boj_mbe_image_admin_styles' );
add_action( 'admin_print_styles-post-new.php', 'boj_mbe_image_admin_styles' );

function boj_mbe_image_admin_styles() {
    wp_enqueue_style( 'thickbox' );
}
```

```
//hook to save the meta box data
add_action( 'save_post', 'boj_mbe_image_save_meta' );

function boj_mbe_image_save_meta( $post_id ) {
    //verify the metadata is set
```