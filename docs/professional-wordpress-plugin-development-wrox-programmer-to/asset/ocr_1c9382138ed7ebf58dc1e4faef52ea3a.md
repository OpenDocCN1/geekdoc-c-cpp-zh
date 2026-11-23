# Saving User Metadata

The function call to save user metadata has the following syntax:

```
```php
<?php
add_user_meta( $user_id, $meta_key, $meta_value, $unique );
?>
```
```

Its parameters follow:

+   > $user_id — In user tables, users are identified by an integer, their user ID. You'll see later how to get a user's ID.
+   > $meta_key and $meta_value — The pair of metadata name and value, like in previous functions covered such as add_option().
+   > $unique — Optional, a Boolean. If true, you cannot add a given user several metadata with the same name. Its default value is false, meaning that if you don't specify it, you implicitly allow duplicate meta keys. For code clarity, it's recommended that you don't omit this parameter.

The various option types previously covered have to be unique, but several metadata for a given user can have the same key. This can make sense to store, for instance, multiple book titles a user would own:

```
```php
<?php
add_user_meta( 3, 'books', 'Professional WordPress', false );
add_user_meta( 3, 'books', 'I Love WP', false );
?>
```
```

Depending on the context, it can also make sense to state that a particular metadata key needs to be unique. Back to BOJ's Admin Lang: Storing a user's choice for an interface language is an example of a setting that cannot have multiple values:

```
```php
<?php
add_user_meta( 3, 'boj_adminlang_lang', 'es_ES', true );
?>
```
```

This says that user #3 will want the interface to be translated using locale es_ES (see Chapter 5, “Internationalization,” for more details on locales).

# Updating User Metadata

The syntax of function update_user_meta() follows:

```
```php
<?php
update_user_meta( $user_id, $meta_key, $meta_value, $prev_value );
?>
```
```

The first three parameters are obvious by now. The fourth parameter, if specified, states which metadata key should be updated. If omitted, all the user's metadata with this $meta_key will be updated.