# # Transient Ideas

Any time you want to store data with a short time to live, you should probably use the transients. Following are a few examples of tasks or plugin features that would be a perfect application of the Transient API:

+   - A corporate blog where the clients want to display the current value of their share price
+   - Current number of Facebook friends
+   - Last tweet from a Twitter account
+   - Latest article fetched from an RSS feed

# # SAVING PER-USER SETTINGS

The plugins give WordPress users more control over their site with more options. Usually, a plugin adds a page under the Settings menu where you can modify the options and tweak how WordPress works.

There are situations in which such a feature implementation (that is, affecting the way an entire WordPress setup operate) is not ideal. In a single site with multiple users for instance, you might want to allow per-user settings instead of global options.

# # Crafting a Plugin

Imagine your newest client being a corporation with both English and Spanish employees. Your job, while working on its corporate intranet CMS (based on WordPress, of course), is to allow employees to select the language in which the interface of WordPress' backend will display.

As per your naming conventions, you can name this plugin BOJ's Admin Lang and use `boj_adminlang` as a prefix. While learning how to use functions needed to save and get per-user settings, you can build this plugin.

# # User Metadata

Data about users are kept in two places in WordPress' database:

+   - Core information primarily used by the login process (name, email address, date of registration, and password) is stored in table `wp_users`.
+   - Meta information, that is, the other data about the user (bio, contact info, Visual Editor preference and so on) resides in table `wp_usermeta`.

The user metadata table has been designed to store anything related to a user and to be easily extensible. To do so, a set of functions enables easy access to these records: `add_user_meta()`, `update_user_meta()`, `get_user_meta()`, and `delete_user_meta()`.

These four functions are similar to the ones from the Options API, with an interesting twist: They enable duplicate data.