# ### C++

Vertical tab appears in Table 5, 2.13.2p3. There is no other description of this escape sequence, although the C behavior might be implied from the following wording:

> > The facilities of the Standard C Library are provided in 18 additional headers, as shown in Table 12:

17.4.1.2p3

# ### Common Implementations

In most implementations a vertical tab moves the active position to the next line, with the relative position within the line staying the same.

266 If the active position is at or past the last defined vertical tabulation position, the behavior of the display device is unspecified.

# ### Commentary

The intended behavior is likely to vary between terminals and printers.

# ### C90

> > If the active position is at or past the last defined vertical tabulation position, the behavior is unspecified.

# ### Common Implementations

Many display devices do not define vertical tabulation positions; this escape sequence simply causes the active position to move to the next line. The behavior is the same as when a new line escape sequence is written at the end of a page, or screen.

267 Each of these escape sequences shall produce a unique implementation-defined value which can be stored in a single char object.

escape sequence ... in char object

# ### Commentary

These escape sequences are defined to be members of the basic execution character set and also to fit in a byte.

The mapping to this implementation-defined value occurs at translation time. The execution time value actually received by the display device is outside the scope of the standard. The library function fputc could map the value represented by this single char object into any sequence of bytes necessary.

221 basic execu-
tion character set

222 basic char-
acter set in a byte

# ### C++

This requirement can be deduced from 2.2p3.

# ### Other Languages

Java explicitly defines the values of the escape sequences it specifies.

# ### Common Implementations

The specified escape sequences are available in the Ascii character set (and thus also in ISO 10646).

> ISO 10646

268 The external representations in a text file need not be identical to the internal representations, and are outside the scope of this International Standard.

# ### Commentary

The Committee recognizes that host file systems may use a representation for text files that is different from that used for binary files. The output functions will know the mode with which a stream was opened and can process the bytes written appropriately. There is a guarantee for binary files, which does not hold for text files, that the bytes written out shall compare equal to the same bytes read back in again.