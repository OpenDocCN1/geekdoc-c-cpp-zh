# Example Resolved

MCHS Trading decides to use the customers' email addresses as their login names. This has the advantage that it is unique and the customer should be able to remember it easily. The disadvantage is that many customers change email addresses frequently (as they change providers or use new services), and some customers use the same email address for multiple members of a household, reducing its uniqueness.

# Known Uses

Examples of natural keys are as follows:

+   - For people—Their name, email address, passport number, driver's license number, tax identification number, and (sometimes) physical address or mobile phone number (though these latter are recycled in the context of individuals so must be treated with caution as natural keys)
+   - For organizations—The DUNS number, the legal entity name
+   - For products—Universal Product Code (UPC), stock-keeping unit (SKU), International Standard Book Number (ISBN)
+   - For assets—Serial number, make + model + date purchased
+   - For locations—Physical address, geospatial coordinates (latitude/longitude)

# Related Patterns

The INFORMATION PROFILE REPORT pattern can provide information on the information key(s) in each information collection.

# Mirror Key

![](bbox=[0.21, 0.655, 0.33, 0.705])

# Context

An INFORMATION ENTRY typically represents something discrete—for example, a concept, person, thing, event, or activity—that is also documented in other information collections owned by the organization. Customers, suppliers, external publications, and other sources often refer to it outside of the organization, too. Having a unique identifier for each information entry is useful to be sure that people and systems are referring to the same instance, both for retrieving the right stored information or linking between information entries.

# Problem

What is the appropriate scheme for identifying the information entries in a new information collection that is provisioned from an existing information collection?