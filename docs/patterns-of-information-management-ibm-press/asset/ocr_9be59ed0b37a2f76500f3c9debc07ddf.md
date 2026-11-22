The precise mechanism used by the information service to access the information collection is described by the information service implementation patterns:

+   • LOCAL INFORMATION SERVICE

+   • REMOTE INFORMATION SERVICE

+   • TRIGGERING INFORMATION SERVICE

# Consequences

# Benefits:

+   • Software developers who are writing new information processes are more likely to use stored information appropriately because the information service formats it for their needs.

+   • The information processes are isolated from the provisioning mechanism used to supply the information through the information service. This creates opportunities to consolidate and improve the information “behind the scenes” without affecting the implementation of the information processes.

+   • Information collections can use a canonical form with a more complete scope and coverage than local programmers need. The information services expose useful subsets of this information, making them consumable to a broader set of information processes.

# Liabilities:

+   • If information services are not properly defined, cataloged, and communicated, redundant and inconsistent information services can be created, making it difficult to understand which to use and when.

+   • Using this pattern may result in additional latency if the format of the information as it is stored is very different from the format that is used by the information services. This can become a significant and unnecessary overhead for a popular information service if the information values are relatively static and suggests the need for a REFERENCE USAGE copy of the information for these information collections.

# Example Resolved

MSCH Trading's E-Shop application provides six information services to support its three main information processes:

+   • Verify customer—Compares the customer’s input with the stored account details from the customer details collection

+   • Get payment details—Retrieves details of the customer’s preferred payment method