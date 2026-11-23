
## Adding Only Fields

Of course, it can even make sense to add just one field and no section header to an existing page. Now modify the function in the previous example:

```php
<?php
function boj_myplugin_admin_init() {
    register_setting(
        'privacy',
        'boj_myplugin_options',
        'boj_myplugin_validate_options'
    );
    add_settings_field(
        'boj_myplugin_text_string',
        'Enter text here',
        'boj_myplugin_setting_input',
        'privacy',
        'default'
    );
}?>
```

Your singular field will be added to the 'default' field set of the 'privacy' section, as seen in Figure 7-5.

![](img/faa0d738571cb7845db4182d73d9a51c_200_0.png)

FIGURE 7-5

## WordPress’ Sections and Setting Fields

To add a section to an existing page or a field to an existing section, all you need to know is the slug name of the page. Table 7-1 includes every section and field set names found in WordPress 3.0's Settings pages.

TABLE 7-1: List of Core Sections and Fields

| WORDPRESS' SETTINGS PAGES | SECTION NAMES | FIELD SET NAMES |
|---|---|---|
| General Settings (options-general.php) | 'general' | 'default' |
| Writing Settings (options-writing.php) | 'writing' | 'default' 'remote_publishing' 'post_via_email' |
| Reading Settings (options-reading.php) | 'reading' | 'default' |
| Discussion Settings (options-discussion.php) | 'discussion' | 'default', 'avatars' |
| Media Settings (options-media.php) | 'media' | 'default', 'embeds', 'uploads' |
| Privacy Settings (options-privacy.php) | 'privacy' | 'default' |
| Permalink Settings (options-permalink.php) | 'permalink' | 'optional' |

## User Interface Concerns

Electing to add your plugin settings to a separate page or to a core WordPress page is often a matter of choosing the right user interface for the right end user.

When working on a site for a client, you may focus on delivering a key-in-hand CMS solution and not on explaining what is WordPress and what is a plugin extending its features. Adding your plugin settings to a core Settings page can enhance its integration into WordPress' backend because it won't appear different from other core settings. From the client's point of view, your plugin is a core element just as any other built-in feature.

On the contrary, if you intend to make your plugin available for download, you can target people who probably understand the concept of adding new features to a core set. These people will naturally search for a custom menu where they can manage your plugin. If you opt for adding fields to an existing page, be sure to explicitly tell users about it, for instance in the plugin documentation.

## THE TRANSIENTS API

You sometimes need to store volatile values in the database. For instance, picture a plugin that would retrieve the name of the song currently on air from an online radio site. In essence, such data has a short life span because it usually changes every three or four minutes.

To be efficient and avoid polling the online radio too often, your plugin could then fetch the song title and keep it for at least three minutes before checking for a fresher value.

The Transients API offers a simple way to temporarily store cached data in the database. It is similar to the Options API, with the added attribute of an expiration time after which the option will be considered expired and deleted.

The Transients API uses three functions: `set_transient()`, `get_transient()`, and `delete_transient()`. In the following sections you learn how to use them.

## Saving an Expiring Option

Imagine that your plugin has determined the current song on the online radio to be "I Heart WordPress" by the famous fictional band WROX Hackers. You are going to save this information, stating that it will be valid for 3 minutes:

```php
<?php
set_transient( 'boj_myplugin_song', 'I Heart WordPress', 180 );
?>
```

As you can see, the analogy with `add_option()` is obvious: first a transient name and then its value. The novelty here is a number of seconds as a third parameter, which indicates the duration of the transient validity.

## Retrieving an Expiring Option

On every page request, your plugin would now get this transient value:

```php
<?php
$song = get_transient( 'boj_myplugin_song' );
?>
```

The behavior of function `get_transient()` is as follows:

- If the transient exists and is still valid, return its value.
- If the transient has expired or has never been set before, return Boolean false.

## Deleting an Expiring Option

To manually delete a transient, use function `delete_transient()`:

```php
<?php
delete_transient( 'boj_myplugin_song' );
?>
```

This function returns `true` if successful, `false` otherwise, for the instance when the transient cannot be found in the database.

Using transients does not clutter the database because expired ones are automatically deleted when you attempt to get their value. Typically, you will not have to use this function, except during an uninstall procedure.

## A Practical Example Using Transients

Now see what your plugin would look like.

![](img/faa0d738571cb7845db4182d73d9a51c_203_0.png)

```php
<?php
// Fetches from an online radio a song title currently on air
// boj_myplugin_fetch_song_title_from_radio()
// ... code to fetch data from the remote website
return $title;
}

// Get song title from database, using a 3 minute transient, and return it
function boj_myplugin_get_song_title() {
// Get transient value
$title = get_transient( 'boj_myplugin_song' );

// If the transient does not exists or has expired, refresh it
if (false === $title) {
    $title = boj_myplugin_fetch_song_title_from_radio();
    set_transient( 'boj_myplugin_song', $title, 180 );
}

return $title;
}?>
```

Code snippet plugin3-transients.php

The `boj_myplugin_fetch_song_title_from_radio()` function would do the following:

- Fetch data from the remote radio website
- Parse this data to extract the current song title
- Return this song title

Such tasks are beyond the scope of this chapter, but you learn how to do them in Chapter 9, which deals with HTTP requests.

Function `boj_myplugin_get_song_title()` is a complete example of how to use transient functions: Get a transient, and if it's false then refresh its value and restore it.

## Technical Details

Due to their volatile nature, transients benefit from caching plugins, where normal options don't. For example, on server setups using memcached (a memory caching system) and a memcached plugin, WordPress stores transient values in fast memory instead of in the database. For this reason, never assume transients live in the database because they may not be stored there at all.

## Transient Ideas

Any time you want to store data with a short time to live, you should probably use the transients. Following are a few examples of tasks or plugin features that would be a perfect application of the Transient API:

- A corporate blog where the clients want to display the current value of their share price
- Current number of Facebook friends
- Last tweet from a Twitter account
- Latest article fetched from an RSS feed

## SAVING PER-USER SETTINGS

The plugins give WordPress users more control over their site with more options. Usually, a plugin adds a page under the Settings menu where you can modify the options and tweak how WordPress works.

There are situations in which such a feature implementation (that is, affecting the way an entire WordPress setup operate) is not ideal. In a single site with multiple users for instance, you might want to allow per-user settings instead of global options.

## Crafting a Plugin

Imagine your newest client being a corporation with both English and Spanish employees. Your job, while working on its corporate intranet CMS (based on WordPress, of course), is to allow employees to select the language in which the interface of WordPress' backend will display.

As per your naming conventions, you can name this plugin BOJ's Admin Lang and use `boj_adminlang` as a prefix. While learning how to use functions needed to save and get per-user settings, you can build this plugin.

## User Metadata

Data about users are kept in two places in WordPress' database:

- Core information primarily used by the login process (name, email address, date of registration, and password) is stored in table `wp_users`.
- Meta information, that is, the other data about the user (bio, contact info, Visual Editor preference and so on) resides in table `wp_usermeta`.

The user metadata table has been designed to store anything related to a user and to be easily extensible. To do so, a set of functions enables easy access to these records: `add_user_meta()`, `update_user_meta()`, `get_user_meta()`, and `delete_user_meta()`.

These four functions are similar to the ones from the Options API, with an interesting twist: They enable duplicate data.
