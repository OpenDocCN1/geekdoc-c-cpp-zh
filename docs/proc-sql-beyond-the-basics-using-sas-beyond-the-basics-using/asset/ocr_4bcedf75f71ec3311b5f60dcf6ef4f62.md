ODS was first introduced in version 7 as a way to improve the way traditional SAS output looks. It enables quality looking output to be produced without the need to import it into word processors such as Microsoft Word. Since then, many additional output formatting features and options are available for SAS users to take advantage of. With ODS, users have a powerful and easy way to create and access formatted procedure and DATA step output.

# ODS and Output Formats

ODS statements are classified as global statements and are processed immediately by SAS. With built-in format engines, which are referred to as output destinations, ODS prepares output using special formats and layouts. Figure 3.1 illustrates the types of output that can be produced with ODS.

# Figure 3-1: ODS Output Destinations

![](bbox=[0.19, 0.39, 0.77, 0.69])

The PROC step and the DATA step produce output in the form of an output object to any and all open destinations. An output destination controls what format engine is turned on during a step or until another ODS statement is specified. One or more output destinations can be opened concurrently. When a destination is open, one or more output objects can be sent to it. Conversely, when a destination is closed, output objects are not sent to the destination.