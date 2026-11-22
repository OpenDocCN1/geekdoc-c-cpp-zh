to be sure that people and systems are referring to the same instance, both for retrieving the right stored information or linking between information entries.

# Problem

An information entry being created by an information process represents an object that already has one or more unique identifiers by which it is known in the real world.

Is it possible to make use of one of these unique identifiers as the information key for an information collection? This would make it easy to locate the information entry when the request comes from an external party.

# Example

MCHS Trading's E-Shop application needs to create an information entry to store the account details of a customer registered with its online shopping website. Each customer must have his or her own unique account name (as well as an email address) for confirming orders and other related communication.

# Forces

+   Multiple ways to identify a particular piece of information often exist in the real world—These are often not completely unique. For example, there are many people who have the same name—particularly those in the same family, possibly at the same address.

+   Many information collections use their own scheme for identifying their information entries—This is particularly true of information collections implemented in applications where LOCAL PROVISIONING is assumed.

+   Incomplete or incorrect data may result in incorrect identification and labeling of information entries.

+   Information may be overloaded with local data—Organizations may reuse natural keys for specific local processing purposes, resulting in incorrect identification of information entries.

+   Many applications are designed with only local scope in mind—This can cause issues in ensuring unique identifiers when information is distributed beyond its original scope.

# Solution

Use the existing unique identifier as the information key for entries in this collection.

This unique identifier may already be stored in the information entry as one or more attributes. See Figure 5.28.