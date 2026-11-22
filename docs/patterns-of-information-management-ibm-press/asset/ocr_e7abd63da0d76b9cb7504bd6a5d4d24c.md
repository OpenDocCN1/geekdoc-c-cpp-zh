# Example

The E-Shop application has information processes that need to store information about the people who have registered to use the E-Shop website. These details include their account identifier, password, default delivery address, and privacy preferences.

# Forces

Many of the values used by these information processes are also required by other information processes, which may also be implemented as if they were the only activity updating the information.

# Solution

Provide information collections within the information node for the sole use of its information processes. These information collections will then only have information entries that are created by the locally hosted information processes. These types of information collections are said to have a local scope.

Periodically review and prune the information that is retained by the information node to keep it appropriately scoped.

# Example Resolved

The E-Shop application has an information collection for customer details. Each entry in this information collection represents a customer who has registered to use the E-Shop website. Customers who only use the mail-order service are not listed in this information collection.

# Consequences

# Benefits:

+   - The information collection only contains information that is relevant to the information processes that are using it.

# Liabilities:

+   - The information collection will not reflect a complete picture from an organization's point of view.

+   - Information provisioning must be used with great care to synchronize new values stored in the local information collection with other parts of the information supply chain.

# Known Uses

Most applications host information collections with a local scope.