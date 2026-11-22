# Table 6.2 Information Request Patterns—Distribution

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| | CREATE INFORMATION REQUEST | An information process needs to create an information entry in an information collection located on a remote node. | Send the information to the remote information node. The information node will store the information and return an acknowledgement as possibly the key value of the new information. |
| | DELETE INFORMATION REQUEST | An information process needs to delete an information entry in an information collection located on a remote node. | Send enough data to identify the information that should be removed to the remote information node. The remote information node will remove the requested information and send an acknowledgement that it has gone. |
| | UPDATE INFORMATION REQUEST | An information process needs to update an information entry in an information collection located on a remote node. | Send the new values, and enough details to identify the information to be updated to the remote information node. The remote information node will update the requested information and send an acknowledgement that it has completed the task. |

Table 6.3 shows how information is retrieved from a remote information collection. Notice that the information being distributed is sent in the response.

# Table 6.3 Information Request Patterns—Remote Retrieval

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| | RETRIEVE ONE INFORMATION REQUEST | An information process needs an information entry on a remote information node. | Send enough details to the remote information node to describe the information that is required. The remote information node will send the information as a response. |
| | RETRIEVE CURSOR INFORMATION REQUEST | An information process needs to step through a selection of information entries one at a time. These information entries are located on a remote information node. | Send enough details to the remote information node to describe the information that is required. The remote information node will respond with a cursor. The cursor can be used to retrieve each piece of information using the RETRIEVE ONE INFORMATION REQUEST pattern. |