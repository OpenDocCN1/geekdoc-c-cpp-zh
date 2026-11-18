# Designing the methods

Each method must now be designed. This involves specifying the effect of each method in detail. It is normal to use a structured format for writing this involving the specification of:

+   - the purpose of the method
+   - the inputs of the method
+   - the values that are changed by the method
+   - any side effects (such as output on a screen or changes to a file of data) that the method may produce

The format of this information should be fixed and, in practice, might well be recorded on some suitable form.

For example, the specification for the display method of the Duck object type would be:

| Name | display |
| Object type | Duck |
| Purpose | Displays the details of a duck on the screen |
| Inputs | a Duck object |
| Values Changed | None |
| Side Effects | Display on the screen |

This specification would be extended in the final design process to include a precise description of the layout for the display; this might well make use of a diagram. In practice it is likely that the analyst would use some sort of form to record the specification for the programmer.

The sell method has an input: the programmer must provide a reference to the reserve to which the duck has been sold. This method also carries out a rather more complicated task than simply displaying the values on the screen, so a more lengthy description of its effect would be provided:

| Name | sell |
| Object type | Duck |
| Purpose | Records that a duck has been sold |
| Inputs | a Duck object and a Reserve object |
| Values Changed | a "sold to" attribute of the duck |
| Side Effects | None |
| Description | The value of the "sold to" attribute of the duck should be changed to store the Reserve object provided. If this value already indicates that the duck has been sold an error message should be displayed and no changes should be made |

Obviously this detailed description can become very complex. Worse than that it can be very hard to write it with precision; if the programmer misinterprets what the analyst has written the final program will not work as expected.

For this reason it is useful to be able to write the description out in a slightly more formal and unambiguous way. The normal way to do this is to write in a form of pseudocode. This is a form of language that is much more terse and precise and is, in fact, quite close to a computer programming language. There are no hard and fast rules for writing pseudocode (although some software companies may have a preferred or recommended style), except that anything