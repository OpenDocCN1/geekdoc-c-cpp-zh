+   8. Now add the second step for what happens after the approval task is completed. Call this step Publish Policy. Insert a new condition of “if any value equals value.” You can use this to see if the outcome of the approval process is approved or declined. In the If value you need to define a workflow lookup by selecting the hot key, then the function key (fx). For data source use “workflow variables and parameters.” In Field from Source, select Variable: Is ItemApproved, and click OK. You can now select the second value hot key, which should automatically give you a drop-down of Yes and No. Select Yes.

This gives you an approval branch for what you want to happen if the new policy document meets with approval. You now want to copy this document to the published-policy library by once again using the Copy List Item action you used in the first workflow. Only now you want the destination to be the published-policy library. You also want to ensure that this document is not lying around in multiple libraries, so add the Delete item to this branch as well.

+   9. Next, you need to define what happens in this workflow if the document is not approved. In this case you want to copy the item back to the draft document library so that the author can modify and resubmit, then e-mail and notify the team.

Once you have completed like that in Figure 16-20.

![](bbox=[0.46, 0.32, 0.87, 0.53])

FIGURE 16-20

Now that you've seen what you can do with a workflow made from scratch, you should also learn a few situational-use cases for SharePoint workflow that may come in handy as you build other workflows.

# Taking Advantage of Workflow Processes and Content Types

The more you learn about SharePoint the more you'll find that one of its best features is content types. Unfortunately this wonderful concept/feature goes largely underutilized. Covering content types in any detail is beyond the scope of this chapter. However, once you have started to take advantage of content types you should be able to see ways in which these also can help you take advantage of workflow processes. In SharePoint 2007 this was a more difficult task, because associating workflow with content types was only possible by leveraging those workflows created in Visual Studio. In SharePoint 2010 this becomes quite simple and can be a very powerful tool for you. Here's an example.

Take a simple need to have a set process for approving all contracts in your organization. Naturally, you have created a base-level content type for contracts. This content type has a series of properties associated with it that will be carried to any library in the site collection you associate it with. You also want to make sure that all contracts go through a legal review regardless of what site or library they get stored in. One way to accomplish this is to associate an Approval workflow with the Contracts content type.

Assume that you have built a custom approval process for contracts in SharePoint Designer, and that you already have created a Contracts content type. Rather than going through the typical step