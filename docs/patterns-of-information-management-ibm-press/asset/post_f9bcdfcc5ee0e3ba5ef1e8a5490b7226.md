
## Related Patterns

Information services provide the means to implement service level provisioning patterns, including USER SHARED PROVISIONING, CACHE PROVISIONING, and SERVICE-ORIENTED PROVISIONING.

The INFORMATION MODEL and INFORMATION SCHEMA patterns describe definitions of information structures.

## Information Service Implementation Patterns

All information services provide well-defined information interfaces for the information processes. The variations of this basic pattern shown in Table 5.2 describe how the access to the information collections is implemented. There are three patterns: Information is accessed within the local information node, via an information request, or it is constructed from multiple sources.

### Table 5.2 Information Service Implementation Patterns

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| [Icon] | LOCAL INFORMATION SERVICE | The information requested by an information process is located in an information collection hosted on the local information node. | Interact directly with the local information collection whenever the information process calls the information service. |
| [Icon] | REMOTE INFORMATION SERVICE | The information requested by an information process is stored in a different information node. | Issue an information request to call an information service hosted in an information node that has access to the required information. |
| [Icon] | TRIGGERING INFORMATION SERVICE | The information requested by an information process is dispersed among multiple information collections. | Partition the request into calls to other information services that between them have access to the requested information—then combine and return the results. |

## Local Information Service

### Context

An information process is using an information service. How is this information service accessing the information from the information collections?

### Problem

The information requested by an information process is located in an information collection hosted on the local information node.

How does the information service retrieve and maintain the information requested by the information processes?

### Example

The MCHS Trading E-Shop application has a login information process that needs to access information about a customer’s account in order to validate that customer’s identity and operate according to the predefined preferences.

### Forces

- Different structures of information—The structure of the information that is stored may be different from the needs of the information process.
- Specialized information collections are the fastest—Information collections designed specifically for an information process, and stored locally in the same information node as the information process, typically provide the fastest access to the information for the information process.
- Information in motion needs protection—As information is requested within an information node, it needs protection to ensure it is not intercepted and either stolen or changed in an unauthorized way.
- Information copies add cost—Every copy that is made of some information values costs money to store and maintain.

### Solution

Interact directly with the local information collections whenever the information process calls the information service.

Every information collection provides a basic interface for retrieving and maintaining the information it retains. The information service uses this interface to access the stored information. See Figure 5.5.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_278_0.png)

Figure 5.5 Local Information Services.

### Consequences

### Benefits

- With this pattern, the information collection and the information processes using it are located in the same information node. This is typically the fastest way to supply information and typically the information collections are styled to favor the needs of the local information processes.

### Liabilities

- If an organization only uses local information services, shared information must be copied into information collections located in each information node to ensure it is local to all of the information processes that need it. This results in high cost of moving, storing, and managing the copies.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_279_0.png)

Figure 5.6 Local Information Services

### Example Resolved

The login information process calls the verify customer information service that, in turn, calls the customer details information collection to retrieve the stored details about the customer. The login process then compares the results with the input from the customer and acts accordingly.

### Known Uses

Local information services are interfaces that are private to the information processes within the local information node. An information node may be implemented with multiple server processes. For example, it could be implemented with an application server and a database where the processes may be making network requests to access the stored information. However, only the locally hosted information processes need to be changed when the information service changes.

### Related Patterns

This is an information access implementation pattern for an INFORMATION SERVICE.

Local information services patterns are used in localized provisioning patterns, such as USER PRIVATE PROVISIONING and APPLICATION PRIVATE PROVISIONING.

## Remote Information Service

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_279_1.png)

### Context

An information process is using an information service. How is this information service accessing the information from the information collections?

### Problem

The information requested by an information process is stored in a different information node.

The information values are changing rapidly and there is a strong desire not to create a local copy of the information for the information process because of the cost of keeping it synchronized with the original information collection. How is this information supplied to the information process?

### Example

MCHS Trading plans to add the ability for an E-Shop customer to cancel an order that has not yet been shipped. The Cancel Order information process in the Customer-Care information node will implement this capability using the process in Figure 5.7. How is information supplied to this information process?

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_280_0.png)

### Forces

- Information nodes are not always available—The information collection hosted on a remote information node may not be available when the information process requires information.
- Redundant information nodes add cost—When the information process requires an information collection and the primary information node is unavailable, a redundant or mirror node may be required, resulting in additional storage costs.
- Communication costs—It takes time to transfer information from one information node to another.
- Information in motion needs protection—As information is transferred between information nodes, it needs protection to ensure it is not intercepted and either stolen or changed in an unauthorized way.
- Closed application information—Many applications have information collections that store information in proprietary formats that cannot be easily accessed outside of the application.

### Solution

Issue an information request to call an information service hosted in an information node that has access to the required information.

An INFORMATION REQUEST is a pattern that describes how to package up a request for an information service and send it to another information node to execute. The information request then packages up the results and sends them back to the local information service. See Figure 5.8.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_281_0.png)

Figure 5.8 Remote information service.

In most cases, the remote information service uses INFORMATION CONFIGURATION to determine the network location of the information service it must call. This configuration is typically static—either hard-coded in the remote information service or read from configuration at startup. In circumstances where this linkage needs to be more flexible, it is possible to have a dynamic registry of information services that the remote information service contacts to looks up the network information each time it issues an information request.
