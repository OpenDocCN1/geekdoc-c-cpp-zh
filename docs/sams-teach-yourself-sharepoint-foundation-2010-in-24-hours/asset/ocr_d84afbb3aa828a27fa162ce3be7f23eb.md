2. First select Step 1; then click Step on the ribbon, and an empty Step 2 is created below Step 1.

3. Let's leave Step 1 there, but this time let's say that we want something to happen when MyAdmin amends a document. We want to change the list that the message is sent to in this case, but we still want the message to be sent when something is amended (by MyAdmin). In Step 2 we also select the Announcements list and give Title a value. We then select Add and get a list of fields from the Announcements list. We select Body from that list and write some text in it. Click OK to display Figure 22.18.

![](bbox=[0.05, 0.31, 0.72, 0.51])

4. We now click Save and then Publish. An item is created in the calendar if MyContrib amends something, and a different item is created in Announcements if MyAdmin amends something. (To remove Step 1, click the drop-down that appears to the right of the If Modified By SPF1 \Mycontrib Line and select Delete Condition.)

Q. How about Else If? How does that work?

A. Go again to the present workflow. There is an Else-If Branch option in the ribbon provided you first select (single-click) a condition or an Action. (It is not available if you select a step.)

Q. How about just adding an action to an existing condition?

A. To do that, you need to select the action already listed. Then select Action from the toolbar. Select an action and fill in the rest of the information. As shown in Figure 22.19, after you select email, the system needs to know who to send the email to.