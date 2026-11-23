# # CREATING CUSTOM POST TYPES

By default, WordPress has several predefined post types that enable users to create and manage the content of their site. For the average blog user, these post types are all they ever need.

+   > Post — Blog posts typically presented in order from newest to oldest on the site
+   > Page — Top-level, hierarchical types of content such as About, Contact, and a myriad of other pages
+   > Attachment — Media attached to other post types, such as images and videos for a post
+   > Revision — Revisions of other post types used as a backup system in case a user needs to revert to an older copy
+   > Nav Menu Item — Items added to nav menus using WordPress' built-in menu management system

As WordPress became a more widely used system, other types of content are necessary for running sites that don't fit within this predefined mold, which has traditionally catered to running blogs. WordPress enables plugin developers to create other content types to handle many different scenarios.

# ## Post Type Possibilities

When WordPress 3.0 was released, it opened the door to an endless number of possibilities. Users could use the platform to run any type of web site. WordPress became a serious contender with other, more robust content management systems (CMS). It would no longer need to be considered simply a blogging platform.

Today, you can use custom post types in WordPress to define any type of content. Following is a sample list of ideas that custom post types can handle:

+   > Music collection
+   > Product testimonials
+   > Online store
+   > Famous quotes
+   > Event calendar
+   > Photo portfolio
+   > Book database
+   > Image slideshows
+   > Videos

# ## Registering a Post Type

WordPress makes it easy for developers to step in and create new post types with little code. Before diving into the post type creation process, you need to understand the main function used for creating post types and its arguments.