```
License: GPLv2
/*

add_action( 'admin_menu', 'boj_multisite_create_menu' );

function boj_multisite_create_menu() {
    //create custom top-level menu
    add_menu_page( 'Multisite Create Site Page',
        'Multisite Create Site',
        'manage_options', 'boj-network-create',
        'boj_multisite_create_site_settings' );
}

function boj_multisite_create_site_settings() {
    //check if multisite is enabled
    if ( is_multisite() ) {
        //if the form was submitted lets process it
        if ( isset( $_POST['create_site'] ) ) {
            //populate the variables based on form values
            $domain = esc_html( $_POST['domain'] );
            $path = esc_html( $_POST['path'] );
            $title = esc_html( $_POST['title'] );
            $user_id = absint( $_POST['user_id'] );

            //verify the required values are set
            if ( $domain && $path && $title && $user_id ) {
                //create the new site in WordPress
                $new_site = wpmu_create_blog( $domain, $path,
                    $title, $user_id );

                //if successfully display a message
                if ( $new_site ) {
                    echo '<div class="updated">New site '
                    . $new_site . ' created successfully!</div>';
                }
            }
            //if required values are not set display an error
            } else {
                echo '<div class="error">'
                New site could not be created.
                Required fields are missing</div>';
            }
        }
    }
}
```