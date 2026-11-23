It's a good practice to verify the form field is set prior to retrieving the form field value. If the field is set, your function can use the update_post_meta() function to save the metadata to the post. Notice you're using the esc_url_raw() function to sanitize the URL. This can eliminate invalid characters, remove dangerous characters, and verify the URL has a proper protocol set (http, https, ftp, and so on).

Up to this point this is a fairly standard meta box plugin. Now is where the fun begins! To prompt for the Media Library overlay, you need to use some JavaScript. Create a new file named boj-meta-image.js. This file can contain the JavaScript code that inserts the image URL into your meta box text field when selected from the Media Library. Now review the code.

```
jQuery(document).ready(function($) {

    var formfield = null;

    $('#upload_image_button').click(function() {
        $('html').addClass('Image');
        formfield = $('#boj_mbe_image').attr('name');
        tb_show('', 'media-upload.php?type=image&TB_iframe=true');
        return false;
    });

    // user inserts file into post.
    // only run custom if user started process using the above process
    // window.send_to_editor(html) is how wp normally handle the received data
    window.original_send_to_editor = window.send_to_editor;
    window.send_to_editor = function(html) {
        var fileurl;

        if (formfield != null) {
            fileurl = $('img',html).attr('src');
            $('#boj_mbe_image').val(fileurl);
            tb_remove();

            $('html').removeClass('Image');
            formfield = null;
        } else {
            window.original_send_to_editor(html);
        }
    };
});
```

Remember this is JavaScript code and cannot be surrounded by <?php ?> tags. First, the code opens the Media overlay when the upload_image_button is clicked, which is the name of the Submit button in your meta box. The second part of the code takes the image URL and inserts it into the image URL text field in your form, named boj_mbe_image.