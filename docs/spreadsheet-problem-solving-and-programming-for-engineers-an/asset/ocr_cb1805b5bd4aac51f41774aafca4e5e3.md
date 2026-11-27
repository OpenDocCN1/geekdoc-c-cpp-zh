![](bbox=[0.137, 0.093, 0.862, 0.203])

FIGURE 1.18 Range of numerical storage.

Notice that there are tiny gaps around zero. As indicated in Figure 1.18, in computer parlance, these are together dubbed the *hole at zero*. It is evident that this representation is more than adequate for most engineering and scientific applications. In fact, if the range is exceeded, that usually indicates problems in calculations. If you attempt to enter a number outside the range, it will be entered as text. If you attempt to enter a number in the “hole,” it will appear as zero.

Boolean values are entered and displayed as TRUE and FALSE in a cell. These constants are stored in memory in two bytes (16 bits). A stored value of zero is considered FALSE, and one is TRUE (In general, all nonzero values are considered TRUE.) A formula can provide a logical result.

That brings us to text entries.? If the entry is obviously text, it will be displayed as such in the cell, left-justified. If a string needs to be entered as text but would be interpreted as a number, the entry needs to be preceded with an apostrophe. Figure 1.19 shows several examples. You need to note that you cannot start text entry with a + or – sign but must precede that with an apostrophe. ’

Text is stored by Excel by in a similar manner to most programming languages and software packages. One byte is used to store each character, and a standard code scheme is used called the “American Standard Code for Information Interchange” or ASCII. There are extensive tables of the ASCII codes available. As an example, see https://www.asciitable.com. One byte allows for 2^8 or 256 codes. For example, the code for “A” is 65₁₀ or 01000001₂. Note that the subscript following the number represents the number’s base. Thus, the 10 indicates that 65 is in the familiar base-10 or decimal system whereas the 2 indicates the base-2 or binary system.

| Type in Wednesday [1 X] | Press Enter [2 Wednesday] | Notice that display flows over into next cell. Will be cut off if there is an entry in that cell. |
|---|---|---|
| Type in '3.14159 [3 3.14159] | Press Enter [4 3.14159 '] | Excel provides a warning that a number has been entered as text. |
| Type in width [6 width] | Press Enter [8 #NAME?] | Excel display an error. Entries starting with + or – are expected to be numbers or formulas. Must use an apostrophe, ‘, to start. |

FIGURE 1.19 Examples of text entry.