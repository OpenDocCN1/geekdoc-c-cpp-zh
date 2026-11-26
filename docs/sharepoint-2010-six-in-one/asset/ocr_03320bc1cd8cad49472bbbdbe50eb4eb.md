+   > **Approval:** This will route a document or list item to a person or group for approval or rejection. This workflow can contain a staged model to add different distinct stages to your workflow. Each stage can have different sets of behavior such as serial or parallel processing. A similar workflow is also used by default in the Pages library on all publishing sites. This Approval workflow can be used to manage the page approval process before publishing.

+   > **Collect Feedback:** This workflow will route a document or list item to a person or group to ask for feedback. These reviewers can provide their feedback, which is then put together and sent to the person who started the workflow.

+   > **Collect Signatures:** This routes a document that has been created in either Office 2007 or 2010 applications to a person or group in order to collect their digital signatures on the documents. In order to complete the required steps all participants must add their personal digital signatures to the document where specified. This workflow, although automatically associated with the Document Content type, will appear for a document only if that document contains Microsoft Office signature lines.

+   > **Issue Tracking:** This will route an issue to a person or group to take action and resolve the issue in question. This workflow also can have different states, such as issue opened, issue in review, or issue closed.

+   > **Disposition Approval:** This workflow operates in support of the SharePoint records management process. The process is started on potential records and allows those who participate to either keep or delete the item in question.

+   > **Publishing Approval:** This workflow will route content for approval the same way the Approval workflow does. However, the Publishing Approval workflow is designed for sites with the Publishing feature enabled and is available only on those sites. One important difference you will see from the Approval workflow is that this form hides the options to add approvers, end the workflow on first rejection, end if the document changes, and enable content approval.

+   > **Three-State:** This is designed to track the status of a document or list item through distinct states. Each state is definable based on data from columns in that list or library. A state can be things such as submitted, in review, or completed. A task or set of tasks being completed is often the trigger to move on to the next state.

+   > **SharePoint 2007 Workflows:** These are legacy, and little time will be spent on them.

Each of these workflows can be used many times with unique names in the same library. You will most likely find that the most commonly used will be the Approval and Collect Feedback workflows. Each out-of-the-box workflow can fit basic needs, but you can’t go much beyond that.

# The Association Process

By now you have enabled the core out-of-the-box workflows and you can begin the process of associating each workflow with a list or library as necessary. As you learned in the previous chapter, you need to take certain steps to make a workflow available for use in each list or library. This association process is virtually identical for all SharePoint declarative workflows. The first step is