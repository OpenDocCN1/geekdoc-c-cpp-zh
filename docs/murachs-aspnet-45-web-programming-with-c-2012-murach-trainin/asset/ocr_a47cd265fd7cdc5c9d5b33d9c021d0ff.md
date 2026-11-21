# How to customize content pages

In many applications, you'll want a basic look and feel for the application as
a whole, but you'll want to be able to customize individual pages or groups of
pages. One way to do that is with nested master pages, or master pages that are
also content pages for other master pages. The problem with nested master pages
is that they can quickly become confusing and hard to maintain. For this reason,
this topic will present two other ways to customize individual pages.

# How to add default content to a master page

Default content is a good way to handle scenarios where most of the pages
of an application will be the same, but a few pages will need to make some
changes to the master page content. For example, you may want to remove the
navigation menu from the checkout pages. Or, you may want to put a login
button in the header of some but not all of the pages in an application.

Figure 9-6 shows how to add two types of default content to a master page.
First, if you add a title element to the head element in the master page,
title will be displayed in the browser's title bar or tab for all pages, unless it's
overridden.

Second, if you add content in a placeholder on a master page, that content
will be displayed in all pages, unless it's overridden. In the example in this
figure, the default content in the placeholder is a Label control that will be used
to display the number of days until Halloween.

# How to override and accept the default content
from a content page

Figure 9-6 also shows how to override and accept two types of default
content on the master page. First, you can override the title on the master page
by coding the Title attribute of the Page directive for a content page. If you don't
override it, you accept the title element in the master page.

Second, you can accept the default content in a placeholder by clicking
on its smart tag and choosing the Default to Master's Content command. That
removes the related Content control from the content page. In contrast, if you
don't accept the default content, the default content is automatically overridden
by whatever you add to the related Content control or by nothing if you don't
add anything to it.

If you change your mind after you accept the default content from the
master page, you can click the smart tag for the default content and select the
Create Custom Content from the smart tag menu, as shown in this figure. That restores
the Content control so you can add whatever content you want to it.