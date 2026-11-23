In a previous example, you have saved two book titles for user #3. Now update the second title to replace WP with WordPress:

```
<?php
 update_user_meta( 3, 'books', 'I Love WordPress', 'I Love WP' );
 ?>
```

Omitting the fourth parameter would have updated all the book titles. Back to your polyglot plugin: Because this metadata key is unique, you don't need to pass a fourth parameter. Now set user #3's interface language to empty:

```
<?php
 update_user_meta( 3, 'boj_adminlang_lang', '' );
 ?>
```

# Getting User Metadata

Prior to displaying WordPress' backend interface when a user loads it, your bilingual plugin can check if that particular user has a metadata stating a locale preference. Now see what user #3 prefers:

```
<?php
 $lang = get_user_meta( 3, 'boj_adminlang_lang', true );
 ?>
```

The first and second parameters are the user ID and the metadata key. The third parameter is a bit less obvious: it's a Boolean stating whether you want the return value to be a single value (true) or an array (false).

Your dashboard language plugin stores unique metadata with the name boj_adminlang_lang, so you want that unique value as a string. To fetch the list of books from the previous example, set this third parameter to false to get the following array. (The results are shown as a comment below the function call.)

```
<?php
 $book = get_user_meta( 3, 'books', false );
 // array( 'Professional WordPress', 'I Love WordPress' );
 ?>
```

# Deleting User Metadata

The last function you will learn to use is delete_user_meta(), which returns true if successful and false otherwise (for instance, when the metadata key could not be found in the database). Its syntax follows:

```
<?php
 delete_user_meta( $user_id, $meta_key, $meta_value )
 ?>
```