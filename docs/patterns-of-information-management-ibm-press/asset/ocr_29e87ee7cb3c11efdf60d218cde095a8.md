# # Example

MCHS Trading implements its new Customer Hub incorporating processes to match and merge information entries that relate to the same person. (See the INFORMATION MATCHING PROCESS for more information on this type of processing.) Subsequent calls to the Customer-Care center indicate that some customers' orders were sent to the wrong individuals because some customer records were improperly merged together. Examples of incorrect customer record merging include the following:

+   * "Thomas Jones, 104 W. Elm St., Black Rock, WI" merged with "Thomas Jonas, 104 Elm Ave., Black Rock, WI"
+   * "Wm Holden, 128A Maine Sq, Carmelton, IL" merged with "Will Holden, 128 Main Sq, Carmelton, IL" and "Willia Holden, 128C Maine Sq, Carmelton, IL"

Subtle differences in spelling and location, errors, or a lack of sufficient information values can impact the reliability of such automated processes.

# ## Forces

+   * **Re-creation of information may be required in the sources**—When incorrectly merged data is already loaded into the target information node without the possibility of correctly separating the data, the incorrect data must be deleted in the target, and correct entries be re-created from the originating sources.

# ## Solution

Separate out the values into new information entries, one for each person, object, place, or activity. Archive the original information entry in case the split needs to be reversed or corrected at a later time.

# ## Consequences

# ### Benefits:

+   * The destination information collection in the information supply chain will contain correctly segmented/separated data content.

# ### Liabilities:

+   * If the volume of incorrectly merged data is too high, particularly where manual review is required, data separation can be very costly and could require a reload/merge from the original sources.
+   * If there are many different information flows within the information supply chain, data separation may be applied from differing "authoritative" sources with differing merging and separation rules, resulting in further data quality issues across the information supply chain.