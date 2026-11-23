```
'/[^a-zA-Z0-9]/',
'',
$input['text_string'] );
if ( $validated['text_string'] !== $input['text_string'] ) {
add_settings_error(
'boj_myplugin_text_string',
'boj_myplugin_text_error',
'Incorrect value entered!',
'error'
);
}
return $valid;
} ?>
```

The function now compares the validated data with the original input and displays an error message if they differ (see Figure 7-3).

![](bbox=[0.52, 0.36, 0.93, 0.49])

FIGURE 7-3

# Adding Fields to an Existing Page

You have seen how to create a complete settings page for a plugin and its associated entry in the administration menus. Doing so makes sense if your plugin features a lot of settings and its administration page shows a lot of content.

Sometimes though, it is not worth adding a new menu entry for just one or a few plugin options. Here again the Settings API will prove to be useful, allowing plugin setting fields to easily be added to the existing WordPress setting pages.

# How It Works

Two internal functions, `do_settings_sections()` and `do_settings_fields()`, are triggered to draw sections and fields that have been previously registered, like you did in the example plugin.

Each core setting page calls these two functions, so you can book into them if you know their slug name.

# Adding a Section to an Existing Page

Your previous plugin was adding a whole new section and its input field on a standalone page: You now modify it to insert this content into WordPress’ Privacy Settings page.

```
<?php
function boj_myplugin_admin_init(){
register_setting(
'privacy',
'boj_myplugin_options',
```