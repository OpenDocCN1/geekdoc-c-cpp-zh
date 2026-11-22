# Forces

+   - The set of valid values changes over time.
+   - The valid values need to be displayed in drop-down menus for information users to select.
+   - The valid values may need to be displayed in different languages for different audiences.
+   - Each information node may implement a different set of valid values for an attribute in its information collections.

# Solution

Use a code value for each of the valid values. The code value is stored and translated into a string format when it is displayed to a person.

An information code is defined as a small number of attributes. The first attribute is the code value and the other values are various string representations of that code value. The information code definitions are stored in their own information collection with the code value as the primary key.

The code value is stored in information collections that are using the information code for one of its attributes.

The information processes that consume an attribute containing the code value are written in a generic fashion to access the information code definition and use the values it contains. This avoids hard-coding the values in the information process logic.

# Consequences

# Benefits:

+   - Using an information code definition simplifies the maintenance of the valid values because they can be maintained by updating the information collection rather than having to change the display and validation code.

# Liabilities:

+   - When information flows between information collections that are using information codes, the code values need to be translated from the set used in the source to the set used in the destination. This process is called transcoding.

# Example Resolved

Mail-Shop uses information codes to represent the list of valid values for the courtesy title. This is illustrated in Figure 4.3.