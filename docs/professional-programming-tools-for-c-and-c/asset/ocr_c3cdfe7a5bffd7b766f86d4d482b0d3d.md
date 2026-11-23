![](bbox=[0.07, 0.08, 0.93, 0.53])

Figure 3.1. A PPM file in hexedit. Bytes of the file are shown in hexadecimal in the middle columns. Row addresses are shown in the left. Any bytes that could be ASCII chars are displayed in the right-hand column.

Hex editors can also be used to hack a compiled program. Code is also data. If you have hard-coded strings in your compiled code they will show up in a hex editor, and can be easily modified to achieve all sorts of interesting effects.

If a hard-coded string is a keyword or password used to communicate with an external cloud service you can easily subvert the program's communication. I showed my Data Structures and Algorithms class how to hack game "achievements" systems by modifying keyword strings that were stored in the binary. The game would then tell the server that you had completed a difficult achievement when you had completed a very easy one.

Most hex editors will display each byte in the opened file as a hexadecimal code - 00 to FF. These are usually separated by spaces and grouped in columns and