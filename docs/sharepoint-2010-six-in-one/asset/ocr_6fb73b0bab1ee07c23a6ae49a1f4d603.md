| LIST EVENTS | LIST ITEM EVENTS |
| :--- | :--- |
| | A file was moved. |
| | A file was converted. |
| | *The list received a context event. |
| List-Based Workflow Events | Feature-Based Events |
| *A workflow is starting. | A feature is activated. |
| *A workflow was started. | A feature is deactivating. |
| *A workflow was postponed. | A feature was installed. |
| *A workflow was completed. | A feature is being upgraded. |
| Web Events | List-Based E-mail Events |
| A site collection is being deleted. | *A list received an e-mail message |
| A site is being deleted. | |
| A site is being moved. | |
| *A site is being provisioned. | |
| A site collection was deleted. | |
| A site was deleted. | |
| A site was moved. | |
| *A site was provisioned. | |

Some of the most powerful abilities provided by leveraging the events of SharePoint are those that respond to different workflow events. For now you need to understand the basics of creating an event receiver. Fortunately, Microsoft has made your life easier by baking a lot of this into Visual Studio 2010 with the Event Receiver project type shown in figure 17-6. For this example we create an event receiver that listens to the ItemChanged event and then checks a column in the list for the item status. If that item status is completed it sends an e-mail. To accomplish this, start by launching Visual Studio 2010 and creating a new project with the type of Event Receiver.