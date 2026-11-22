# # Information Request Patterns

Information processes need to access stored information while they are running. This needs to be retrieved synchronously as part of the information process’s logic. The information it needs may be in an information collection that is local (that is, running in the same information node as the information process) or remote (residing in a different information node).

The information request pattern group covers the basic mechanism for requesting information from a remote information collection. Information requests are the underpinning of the REMOTE INFORMATION SERVICE because they enable an information process to interact with an information collection on a remote information node as if it were local.

The lead information request pattern is shown in Table 6.1 and covers the basic mechanism of an information request. This is followed by summaries of more specialized interactions that cover different operations, such as create, update, and delete.

# ### Table 6.1 Information Request Pattern Summary

| Icon | Pattern Name | Problem | Solution |
|---|---|---|---|
| [Image] | INFORMATION REQUEST | An information process needs to work with information located on a remote information node. | Open a communication link with the remote information node and exchange the information and associated commands using an agreed-upon protocol. |

# ## Information Request

![](bbox=[0.38, 0.6, 0.56, 0.64])

# ### Context

An organization’s information is distributed among its INFORMATION NODES.

# ### Problem

An information process needs to work with information located on a remote information node.

The information process will call a REMOTE INFORMATION SERVICE to access the information collection. How is the remote information service implemented?

# ### Example

MCHS Trading’s Customer-Care application needs to work with customer details that are stored in the Customer Hub application.

# ### Forces

+   * Multiple information processes often work with the same stored information. This information may be located on a different information node.