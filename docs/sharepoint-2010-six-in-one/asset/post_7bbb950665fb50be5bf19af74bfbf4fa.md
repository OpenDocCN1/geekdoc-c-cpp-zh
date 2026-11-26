
You should note several things about page scheduling:

- Both major and minor versioning, as well as content approval, must be enabled on a Pages library in order for publishing pages within that library to have the option to be scheduled.

- You cannot schedule an _edit_ of a page to go live at a particular time. Doing so will take the currently published version of the page off the site until the specified date has arrived. If you want to edit the contents of the page, the changes must be published or approved at the time when you want the updated content to go live.

## Approving Your Page

If a Pages library has been configured to require content approval, it's necessary to initiate the approval process on a publishing page when you are ready for the page to go live. You can do this by clicking the Publish tab of the Ribbon. If the page is not already in an approved state, you have the option of initiating the approval workflow by clicking the Submit button on the Publish tab.

This will bring up a form that you will need to fill out. If the approval process or approval form has not been modified, you will have the following fields to fill out:

- **Request:** This is where you can add a personalized note to the person or people approving your page. This message will appear in the e-mail notification each approver receives.

- **Due Date for All Tasks:** This indicates the date by which the entire approval process should be completed. This is especially important if multiple people are involved in the approval process. This notifies approvers that even if one or more of them takes more than the allocated time to approve the page, the entire process should be completed by the date you specify here.

- **Duration per Task:** This is a number indicating the amount of time each approver has to complete his or her particular approval task.

- **Duration Units:** This indicates what unit of time you used in your Duration per Task field, whether that's days, weeks, or months.

- **CC:** Each approver will receive an e-mail when assigned a new task. This field allows you to send a carbon copy of that e-mail to a particular user.

Once the approval process has been kicked off, a task will be added to the Workflow Tasks list that belongs to the same site to which the publishing page belongs. Additionally, approver(s) will receive e-mail notifications that a new page is awaiting approval.

How do approvers know that pages are waiting for approval? There are several ways:

- They will receive an e-mail notifying them that a page is awaiting approval. The e-mail will contain a link to the page.

- They can navigate directly to the Workflow Tasks library for that site. If users have been specifically assigned tasks, they can navigate to the My Tasks view of the task list and see all the tasks assigned to them. If a user is a member of a group that has been assigned the tasks (such as the Approvers group), this user can navigate to the By My Groups view to see all the tasks that have been assigned to any groups of which the user is a member.

- Approvers can click the Site Actions menu and click the Manage Content and Structure link. This will show them a tree view of the site collection. To the right, they will see a toolbar with a button that shows View. When users click that button, they can select the My Tasks view from the drop-down menu. This view will not only show the users any tasks assigned to them in the current site, but it will also show them any tasks assigned to them in any subsite of the currently selected site.

If approvers want to approve or reject the publishing page, they must do so by modifying the tasks list item stored in the Workflow Tasks list. They can do this in two ways:

- They can navigate to the publishing page itself and click the Approve or Reject buttons on the Publishing tab of the Ribbon. This will take them to the task form.

- They can navigate directly to the Workflow Tasks list and view the task form.

If approvers want to leave comments regarding why they took the action they took, they have that option in the workflow task form. They also, by default, have several other options available to them:

- Approve: This approves the item. If the approval process is tied to the publishing process, this will make the page live on the site.

- Reject: This does not allow the page to advance through the approval process.

- Cancel: This allows the user to close the task form.

- Request Change: This keeps the workflow going, but notifies the author that a change is required before the page can be approved.

- Reassign Tasks: This allows the approver to assign this task to some other user.

Once the approval process has been completed, a message will be placed in the Workflow History list saying that the workflow completed properly. You can view the workflow history for a given page by clicking the Status button of the Workflows section on the Publish tab.

## PUBLISHING SITE CONFIGURATION

Now that you have walked through the basic process of creating, editing, scheduling, and approving a publishing page, it’s time to talk about how you can configure a publishing site collection, a publishing site, and a Pages library.

## Creating a Publishing Site

Before any SharePoint site can be created, a site collection must be in place. The easiest way to get a publishing-enabled site is to create a new site collection using the Publishing Portal template, as shown in Figure 9-13. A farm administrator can do this from Central Administration.

![](img/39df14430831d855c0b5afca90612649_261_0.png)

### FIGURE 9-13

This site collection template will automatically create a top-level publishing site, activate the proper features, and create a sample subsite called Press Releases, as well as a Search Center site for searching.

Each publishing site collection must have, at a minimum, the SharePoint Publishing Infrastructure Site Collection feature enabled. This feature, among other things, ensures that the site collection lists and libraries (mentioned previously in the “Publishing Lists and Libraries” section of this chapter) are created.

Once you have your top-level site, you can start creating child sites. You have two choices when creating a publishing site (as shown in Figure 9-14): you can create a site using the Publishing with Workflow site template or you can create a site using the Publishing Site site template.

![](img/39df14430831d855c0b5afca90612649_261_1.png)

### FIGURE 9-14

The Publishing Site with Workflow template will create a new publishing site. In that site, any publishing page that gets created in the Pages library will automatically be routed through an approval workflow. It's possible to modify that workflow, as discussed later in this chapter, as well as to disable or remove it.

The Publishing Site template creates a publishing site without any sort of approval workflow attached to the Pages library. It's possible to create an approval workflow and attach it to the Pages library after the fact, if this template is chosen; this simply means that the process of attaching the workflow is manual, instead of the workflow's being automatically wired up, as it is in the site created with the Publishing Site with Workflow site template.

For a site to have publishing enabled, it must have a site-scoped feature, SharePoint Server Publishing feature, enabled. As mentioned previously, each publishing site (as opposed to site collection) has the following three libraries automatically added: Pages, Documents, and Images. The SharePoint Server Publishing feature ensures that these libraries are available in the site.

## Setting the Site Homepage

Because a SharePoint site's URL is tied to its site structure, it's possible that a user might try to browse to a site by typing in a URL that ends with a slash ("/"), such as http://www.wrox.com/Books/. However, it's not possible to browse a site; users can only browse pages. Because that's the case, every site needs to have its own homepage, also known as a welcome page. The purpose of the welcome page is to give users a page that they can be redirected to when they navigate to a subsite. Imagine that a page called Homepage.aspx has been set up as the welcome page for the Books subsite. Anyone browsing to http://www.wrox.com/Books will automatically be redirected to the publishing page with a URL of http://www.wrox.com/Books/Pages/homepage.aspx.

You can set the welcome page for a site in two ways using the browser. The first is to navigate to the page that you want to serve as the site's homepage and display the Ribbon on the page. You can click the Make Homepage button on the Page tab of the Ribbon to make that page the site homepage. (Remember, this is the homepage for the particular subsite you are browsing, not for the entire site collection.)

Another way to modify the welcome page for a site is to navigate to the Site Settings page, then click the Welcome Page link under the Look and Feel heading. This will take you to a page that lets you browse to the page that you want to serve as your welcome page.

## Modifying the Site Master Page and Style Sheet

Because publishing sites are often used for public-facing websites, site owners frequently want their sites to have a custom look and feel that doesn't make users feel as if they're navigating a typical SharePoint site. The easiest way to customize the look and feel of a site is to create a custom master page and custom style sheet for your site. Once you have done so, a site administrator has the option to easily select and apply a master page and/or a style sheet to a particular site or site hierarchy.
