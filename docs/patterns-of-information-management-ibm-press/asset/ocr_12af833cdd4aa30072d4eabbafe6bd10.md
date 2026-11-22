Figure 5.34 shows the merging of two customer records: 57293200 and 25802823. A new information entry called 75828499 is created, which can be accessed using any of these keys: 57293200, 25802823, or 75828499. Because the Customer Hub supports caller's key, it can also be accessed using the account identifiers as long as the account type is also supplied.

![](bbox=[0.06, 0.23, 0.82, 0.6])

Figure 5.34 Merging information entries in Customer Hub.

# Known Uses

Stable keys are typically stored in Master Data Management (MDM) hubs that are merging and splitting information entries.

# Related Patterns

The MERGE ENTRIES and SEPARATE ENTRIES patterns in the information reengineering steps pattern group describes how information entries are merged together and split apart.

An INFORMATION ASSET HUB supports stable keys to reduce the impact on other information nodes when it merges or splits an information entry.