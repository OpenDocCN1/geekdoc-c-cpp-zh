# Understanding the Criteria Range

The criteria range is an area in a worksheet, separate from a range of data or an Excel table, used to specify the criteria for the data to be displayed after the filter is applied to the range or Excel table. The criteria range consists of a header row that lists field names from the table’s header row and at least one row with the specific filtering criteria for each field. The criteria range specifies which records from the data range will be included in the filtered data.

Criteria placed on the same row are considered to be connected with the logical operator And. That means all criteria in the same row must be met before a record is included in the filtered data. Figure B-2 shows an And criteria range filter to retrieve all equipment that has reached its maximum service and is at its end of use on October 31, 2017.

# Figure B-2 Example of an And filter specified in a criteria range

![](bbox=[0.3, 0.325, 0.93, 0.715])

Criteria placed on separate rows of the criteria range are treated as being connected by the logical operator Or. That means records that meet all the criteria on either row in the criteria range will be displayed. Figure B-3 shows an example of the Or filter to retrieve equipment that is active or stored in the Oak garage.