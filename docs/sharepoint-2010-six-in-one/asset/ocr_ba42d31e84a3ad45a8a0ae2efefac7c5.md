The next section on the Versioning Settings page, Draft Item Security, allows you to configure security for those items that have been saved but have not gone through any approval or publishing process; they are still considered in a draft state. You have three options:

+   > Allow anyone who has read access to the site to see a draft version of the page.

+   > Allow any user who has permission to edit the page to see a draft version of the page.

+   > Allow only the author of a page and whoever is supposed to approve the page to be able to see a draft version of the page.

Typically, in a publishing site, you don't want end users to be able to see draft versions of content, so the first option would not be optimal. By default, the second option is selected.

# Understanding Content Types and Columns in the Pages Library

Each publishing page in SharePoint is associated with a particular content type. If a page is added to your Pages library, and its particular content type has not yet been used in the site, that content type will be added automatically to the list of available content types in the library the first time that page is created. Each time a new content type is added to the Pages library, all columns belonging to that content type, and which have not yet been added to the Pages library's list of available columns, will be added.

This is important for several reasons. First, remember that only certain users have permission to modify library settings. Often, users with contributor rights do not have permission to add content types or columns to any list, including the Pages library. What this means is that if a user with only contributor rights tries to add a page with a new content type to a Pages library, this user might encounter an error, or SharePoint might prevent the user from saving the page using the content type desired.

It's also important to understand about content types and site columns in a publishing site because future updates to content types and site columns are affected by it. When a new content type is added to the Pages library, in actuality a copy of that content type is being added to the library. In the same way, a copy of any site column is being added to that library. Why is this important? If you update the parent content type or site column, from which the Pages library content type or site column has been copied, the change will not automatically be updated in every Pages library. You must ensure that changes made at the site collection or site level are pushed down to all libraries (including Pages libraries) that use them. This is especially important if you add a new site column to a content type. Because a content type's columns were added to the Pages library when content type was first used, SharePoint might not know that it needs to update the Pages library with a new site column when you add a new site column to a content type at the site collection level.

# Modifying the Approval Workflow

By default, when a site is created using the Publishing with Workflow site template, the Pages library is automatically associated with a default Approval workflow. This workflow assumes that pages must be approved by any user who has been assigned to the SharePoint group for Approvers. Luckily, it's possible to modify the approval workflow settings for each individual Pages library.

To do so, click the Workflow Settings link under the Permissions and Management section on the Document Library Settings page of your Pages library. You should see a workflow entitled Page Approval. Click that workflow name to modify it.