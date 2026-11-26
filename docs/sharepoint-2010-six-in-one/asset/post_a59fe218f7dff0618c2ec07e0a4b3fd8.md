
the option to turn off the ability to use SharePoint Designer; this setting is configurable on a site-collection basis as shown in Figure 15-13, as well as on a web application as shown in Figure 15-14.

![](img/39df14430831d855c0b5afca90612649_423_0.png)

## FIGURE 15-13

![](img/39df14430831d855c0b5afca90612649_423_1.png)

## FIGURE 15-14

Disabling the use of SharePoint Designer prevents the use of SharePoint Designer to create and publish workflows, as you can see in Figure 15-15.

![](img/39df14430831d855c0b5afca90612649_423_2.png)

## FIGURE 15-15

However, turning off SharePoint Designer will not disable out-of-the-box workflows. You can disable these workflows on a site-collection basis through the deactivation of that feature as shown in Figure 15-16.

![](img/39df14430831d855c0b5afca90612649_423_3.png)

## FIGURE 15-16

> Additionally, a few special workflows aren't activated by default but can be activated when needed. These workflows, described in more detail in Chapter 16, are:
> > Three-state
> > Disposition
> > Publishing

Consider each of the options for enabling workflow carefully as you design your overall site structure. Though you cannot simply deactivate workflow at the site level, you can reduce permissions in some ways that help curb its use. But more on that aspect in a little bit.

Now the question is where do you enable workflows and for whom? Once you determine that workflow is good and you want your users to take advantage of this feature, you need to determine the answers to a few basic questions. These questions will dramatically help in your implementation of workflow and what tasks may need to take place before you roll it out to your organization. The questions to consider are:

- Who will be creating workflows?
- Who will be associating workflows?
- Who will be participating in workflows?

Do the research and planning for each of these questions and make a list to ensure you can adequately set up permissions. Table 15-7 gets you started.

## TABLE 15-7: Example Planning Worksheet

| GROUP | SITE | WORKFLOW AUTHOR | WORKFLOW PARTICIPANT |
|---|---|---|---|
| HR | HumanResources | Sara | Carter, Leah-Rose, Ella |
| | | | |
| | | | |
| | | | |

## Planning for Workflow Permissions

Now that you have defined who will be doing what with regards to workflow in your SharePoint environment, you need to know what permissions they are going to need to perform those actions. Table 15-8 lays out the permissions required for each part of workflow deployment and participation.

## TABLE 15-8: SharePoint Workflow Permissions

| ACTIVITY | PERMISSION REQUIRED | NOTES |
| :--- | :--- | :--- |
| Deploy workflow | Manage list on the site | |
| Associate workflow with list | Full control of the list or library | During the association process, the owner can require additional permissions to start a workflow |
| Associate workflow with site | Must be a member of the site owner's group | |
| Associate workflow with content type | Must be a member of the site owner's group | |
| Initiate workflow | Edit items | |
| Participate in workflow | Edit items | |
| Terminate workflow | Full control over list or library the workflow is running on | |
| Remove workflow (remove association) | Full control | |

Using this approach gives you a basic idea of how to establish permissions for your site structure based on the people who will be involved in workflow. You should create a chart that identifies the person and permissions, and that maps sites, lists, libraries, and content types to those who are going to be involved. You may also want to set up a special permission group to which workflow authors can be assigned. This planning helps you give just the right number of permissions to each site. However, planning is not just about rights to create or rights to participate in a workflow. Other special considerations must be made, such as the use of Task and History lists.

## Planning for Custom Task and History Lists

SharePoint workflows make heavy use of both the Task and History lists in SharePoint. Each of these lists can contain a significant amount of information about the workflows running on that site. By default all users of that site have read permissions for each of these lists. You should take special care in planning the workflows that will run on each site, to ensure that any workflows containing confidential or personal information are treated as such. An example of this may be a workflow that is responsible for maintaining an annual review for all employees. These review workflows may contain performance as well as salary information. Allowing these workflows to write information to the Task and History lists where any site member can read them may be unacceptable.

But don't fret — you still have options in regard to these special-case workflows.

The first and most obvious way of solving this problem is to restrict permissions to the Task and History lists on a site that contains one of these workflows. However, limiting permissions creates another set of problems for the users of other non-confidential workflows on that site.

Your next option is to create new and more restricted Task and History lists for the confidential workflows that may run on the site. This specification can be done at workflow association time in SharePoint as shown in Figures 15-17 and 15-18.

![](img/39df14430831d855c0b5afca90612649_426_0.png)

![](img/39df14430831d855c0b5afca90612649_426_1.png)

For cases where you are building a new list or library-based workflow in SharePoint Designer, you can also create new Task and History lists or specify existing Task or History lists when creating the workflow, as shown in Figure 15-19.

![](img/39df14430831d855c0b5afca90612649_426_2.png)

Let's take this concept one step further with regard to Task and History lists. Because by default all contributors can see and edit items in either of these lists, they can maliciously edit these items, which can alter a workflow's path, data, or outcome. For SharePoint-based workflows, altering the path, data, or outcome will be problematic. You should take special care to plan permissions appropriately for the Task and History lists on your sites. Additional steps to secure these lists and/or validate information may be necessary.

Another important aspect of workflow planning involves those users who will be responsible for workflow development and association. Special attention should be given to these two groups, specifically in the area of training. Not only will they need to know the steps for developing and associating workflow, but they also will need to know the ramifications. As stated before, many aspects of security, such as visibility of information, need to be understood.

An aspect of security that still needs to be discussed is security for those workflows that have impersonation steps, as shown in Figure 15-20.

![](img/39df14430831d855c0b5afca90612649_426_3.png)

In SharePoint 2010, workflows that are declarative (those that are out of the box or authored in SharePoint Designer) run in the security context of the workflow initiator (the one who started the workflow). A new feature in SharePoint 2010 allows the use of an impersonation step. The impersonation step switches the context in which that workflow is running for *that step* only. During the impersonation step, the workflow will run as the person who performed the workflow association.

As an example of using an impersonation step, imagine a publishing site where Sara is the owner of all the publishing pages. She is responsible for approving all content that gets published, but she has several content writers and contributors. Her contributors Carter or Leah may create new pages and submit them for approval, but they don't have permissions to actually publish them. Sara can create a publishing approval workflow in which Carter and Leah can submit content that goes to Sara for approval. If Sara approves, the content is automatically published to the site as Sara, even though the workflow was initiated by and thus is running in the context of either Carter or Leah as represented in Figure 15-21.

![](img/39df14430831d855c0b5afca90612649_427_0.png)

Some tasks that can be performed only in an impersonation step include:

- Set content approval status
- Create list item
- Update list item
- Delete list item
- Manage list item permissions

Because any workflow that has an impersonation step will run as the person who associated that workflow, those individuals who participate in that activity will need to fully understand what they're doing. They need to trust that tasks running as them are acceptable and are doing actions they approve of.

Keep in mind that most of the preceding information applies specifically to those processes that are considered out of the box or that are created in SharePoint Designer. Workflows that are created
