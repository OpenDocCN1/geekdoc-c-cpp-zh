# KEY TERMS

A stream is a sequence of bytes used in an input or output operation.

**Low-level I/O** is unformatted; that is, bytes are transferred into and out from memory without regard to the type of data they represent.

**High-level I/O** is formatted; that is, bytes are grouped into meaningful units such as integers, doubles, and class object types.

**Unicode** is an extended, international character coding system.

A **typedef** is a C++ statement that provides a synonym for an identifier in a C++ program; it is a way to create a shorter, easier-to-remember nickname for an unwieldy identifier.

The **get()** function takes a character argument and returns a reference to the object that invoked the **get()** function.

The **delimiter character** is the character that terminates data entry.

The **ignore()** function skips any additional characters left in the input stream after data is accepted.

The **getline()** function reads a line of text into the string that is the first argument to the function until it reaches either the length used as the second argument or the character used as the third argument.

**Format flags** or **state flags** are the arguments that determine the state of the **cout** object.

The **setf()** function takes arguments that set the bits of **cout**; that is, the arguments turn the bits in the format flag on.

The **unsetf()** function can be used to deselect a bit in the format flag.

The **width()** function defines the size of the output field in which the next output will be displayed.

The **precision()** function controls the number of significant digits you see in the output.

A **manipulator** (or a **manipulator function**) is used to manipulate, or change, the state of the **cout** object.

The **fixed manipulator** allows you to output a specified number of decimal places.

The **setprecision() manipulator** specifies the number of significant digits displayed; combined with the fixed manipulator, you control the number of decimals that display.

The **setw() manipulator** allows you to set the width of a field for output.

The **setiosflags() manipulator** turns on bit codes for the attributes named as arguments.

The **resetiosflags() manipulator** turns off bit codes for the attributes named as arguments.

The **oct manipulator** displays values in octal form.

The **hex manipulator** displays numbers in hexadecimal form.

The **showbase manipulator** displays octal numbers with a leading 0 and hexadecimal numbers with a leading 0x so you do not mistake them for base 10 (decimal) numbers.