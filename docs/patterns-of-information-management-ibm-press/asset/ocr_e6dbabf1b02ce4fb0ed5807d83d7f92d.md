# Example

MCHS Trading notices that orders are not being received by the Shipping application.

# Forces

+   Issues in IT impact the business—The issues in the IT infrastructure often complicate the activities of a business.

+   An activity takes time—Any IT infrastructure supporting the activity may fail during that processing time.

+   Issues incur cost and time—Addressing issues after failure incurs higher costs in problem determination and resolution, and adds time to the information process.

# Solution

At the heart of an information node is a controlling information process that is responsible for starting and stopping the information node and monitoring its operation while it is running.

The information node management process is present in every information node. It provides a command line and user interface for a person to start, stop, and configure an information node. Calls to this information process may be made from a script to automate the management of the information node.

# Consequences

# Benefits:

+   This process provides the mechanism to manage and configure an information node so its availability and use of resources can be managed.

# Liabilities:

+   There is very little standardization of information node management processes between different types of information nodes. The result is that individual infrastructure operators tend to need to specialize on one or two particular types of information nodes. It makes it hard to standardize the operations of a large and varied IT operation.

# Example Resolved

MCHS Trading discovers that the INFORMATION BROKER responsible for transferring orders from E-Shop and Mail-Shop to Shipping is not running. It uses the information broker's information node management process to start it up and very quickly the new orders start to flow to the Shipping application.