In the current version of Objective-C 2.0, you cannot mark properties used in a protocol as @optional. In this example, you have to leave labelText as a regular method declaration.

# TablePrinter Example

Let's look at another example in detail. The TablePrinter class provides a table printing service for other objects. It prints a single column table of strings with an optional title and optional line numbers. A TablePrinter can create a table for any object as long as the object conforms to the <TablePrinterDataSource> protocol. This is an attractive way to do business. The TablePrinter itself never stores any of the data used in the table. It doesn't have to know what class the data source is or anything about it, only that the data source can answer certain questions (via a message) like “How many rows are in this table?” or “What information goes in row j?”

# Note

The TablePrinter class mimics, in a simplified fashion, the behavior of the AppKit’s NSTableView (on the desktop) and the UIKit’s UITableView (on the iPhone). NSTableView and UITableView are more complicated classes than TablePrinter, but they both get the data they display in the same way as a TablePrinter: They take a data source object that is expected to conform to a protocol and then query the data source using methods from the protocol.

The code for the TablePrinter example is described in the next several sections and consists of the following files:

+   - TablePrinterDataSource.h defines the <TablePrinterDataSource> protocol (see Listing 13.1).
+   - TablePrinter.h and TablePrinter.m are the interface and implementation files for the TablePrinter class (see Listings 13.2 and 13.3).
+   - FruitBasket.h and FruitBasket.m are the interface and implementation files for a FruitBasket class (see Listings 13.4 and 13.5). This is a simple class that is used to test the TablePrinter.
+   - TablePrinterExample.m is the main routine for a program that creates a FruitBasket and uses a TablePrinter to print a table of the FruitBasket’s contents (see Listing 13.6).

When you are done reading this section, you should build and run the program.

# TablePrinterDataSource

The TablePrinter can print a table for any object that conforms to the <TablePrinterDataSource> protocol that is shown in Listing 13.1.