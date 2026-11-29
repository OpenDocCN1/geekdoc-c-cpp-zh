
## 5.2.2 Character display semantics

### Commentary

Although left-to-right is used by many languages, this direction is not the only one used. Arabic uses right-to-left (also Hebrew, Urdu, and Berber). In Japanese it is possible for the direction for the document to bottom from the lines going right-to-left (mainland Chinese has the columns going from left-to-right, in Taiwan it goes right-to-left), or left-to-right with the lines going top to bottom (the same directional conventions as English).

There is no requirement that the direction of writing always be the same direction, for instance, braille alternates in direction between adjacent lines (known as *boustrophedon*), as do Egyptian hieroglyphs, Mayan, and Hittite. Some Egyptian hieroglyphic characters can face either to the left or right (e.g.,  or ), information that readers can use to deduce the direction in which a line should be read.

Some applications need to simultaneously handle locales where the direction of writing is different, for instance, a word processor that supports the use of Hebrew and English in the same document. This level of support is outside the scope of the C Standard.

### C++

The C++ Standard does not discuss character display semantics.

### Coding Guidelines

The direction of writing is an application issue. Any developer who is concerned with the direction of writing will, of necessity, require a deeper involvement with this topic than the material covered by the C Standard or these coding guidelines.

### Example

The direction of writing can change during program execution. For instance, in a word processor that handles both English and Arabic or Hebrew, the character sequence ABCdeGHI (using lowercase to represent English and uppercase to represent Arabic/Hebrew) might appear on the display as JHGdEfCBA.

If the *active* position is at the final position of a line (if there is one), the behavior of the display device is unspecified.

### Commentary

The Committee recognized that there is no commonality of behavior exhibited by existing display devices when the final position on a line is reached.

### C++

The C++ Standard does not discuss character display semantics.

### Common Implementations

Some display devices wrap onto the next line, effectively generating an extra new-line character. Other devices write all subsequent characters, up to the next new-line character, at the final position. On some displays, writing to the bottom right corner of a display has an effect other than displaying the character output, for instance, clearing the screen or causing it to scroll. The *termcap* and *ncurses* both provide configuration options that specify whether writing to this display location has the desired effect.

### Coding Guidelines

Organizing the characters on a display device is an application domain issue. The fact that the C Standard does not provide a defined method of handling the situation described here needs to be dealt with, if applicable, during the design process. This is outside the scope of these coding guidelines.

Alphabetic escape sequences representing nongraphic characters in the execution character set are intended to produce actions on display devices as follows:

### Commentary

This is the behavior of ASCII terminals enshrined in the C Standard.

These escape sequences can also be output to files. The data values written to a file may depend on whether the stream was opened in text or binary mode.

### C++

The C++ Standard does not discuss character display semantics.

### Other Languages

Java provides a similar set of functionality to that described here.

### Common Implementations

Most display devices are capable of handling most of the functions described here.

### Coding Guidelines

A program cannot assume that any of the functionality described will occur when the escape sequence is sent to a display device. The root cause for the variability in support for the intended behaviors is the variability of the display devices. In most cases an implementation's action is to send the binary representation of the escape sequence to the device. The manufacturers of display devices are aware of their customers' expectations of behavior when these kinds of values are received.

There is little that coding guidelines can recommend to help reduce the dependency on display devices. The design guidelines of creating individual functions to perform specific operations on display devices and isolating variable implementation behaviors in one place are outside the scope of these coding guidelines.

### \a (alert)

Produces an audible or visible alert without changing the active position.

### Commentary

The intent of an alert is to draw attention to some important event, such as a warning message that the host is to be shut down, or that some unexpected situation has occurred. A program running as a background process (a concept that is not defined by the C Standard) may not have a display device attached (does a tree falling in a forest with nobody to hear it make a noise?).

### C++

Alert appears in Table 5, 2.13.2p3. There is no other description of this escape sequence, although the C behavior might be implied from the following wording:

> The facilities of the Standard C Library are provided in 18 additional headers, as shown in Table 12:

### Common Implementations

Most implementations provide an audible alert. On display devices that don't have a mechanism for producing a sound, a visible alert might be to temporarily blank the screen or to temporarily increase the brightness of the screen.

### Coding Guidelines

Programs that produce too many alerts run the risk of having them ignored. The human factor involved in producing alerts are outside of the scope of these coding guidelines. Issues such as a display device not being able to produce an audible alert because its speaker is broken, is also outside the scope of these coding guidelines.

### \b (backspace)

Moves the active position to the previous position on the current line.

### Commentary

The standard specifies that the active position is moved. It says nothing about what might happen to any character displayed prior to the backspace at the new current active position.

### Common Implementations

Some devices erase any character displayed at the previous position.

### C++

Backspace appears in Table 5, 2.13.2p3. There is no other description of this escape sequence, although the C behavior might be implied from the following wording:

> *The facilities of the Standard C Library are provided in 18 additional headers, as shown in Table 12:*

### Example

```c
#include <stdio.h>

int main(void)
{
    printf("\b\bHello \b World\n");
}
```

If the active position is at the initial position of a line, the behavior of the display device is unspecified.

### Commentary

Some terminals have input locking states. In such cases an unspecified behavior put the display device into a state where it no longer displays characters written to it.

### C90

> *If the active position is at the initial position of a line, the behavior is unspecified.*

This wording differs from C90 in that it renders the behavior of the program as unspecified. The program simply writes the character; how the device handles the character is beyond its control.

### C++

The C++ Standard does not discuss character display semantics.

### Common Implementations

The most common implementation behavior is to ignore the request leaving the active position unchanged. Some VDUs have the ability to wrap back to the final position on the preceding line.

### Coding Guidelines

While it may be technically correct to specify that the behavior of the display device as unspecified, it does indirectly affect the output behavior of a program in that subsequent output may not appear on that display device.

### \f (form feed)

Moves the active position to the initial position at the start of the next logical page.

### Commentary

Whatever a page, logical or otherwise, is. This concept is primarily applied to printers. The functionality to move to the start of the next page, from anywhere on the current page, is generally provided by printer vendors. Programs might use this functionality since it frees them from needing to know the number of lines on a page (provided the minimum needed to support the generated output is available).

### C++

Form feed appears in Table 5, 2.13.2p3. There is no other description of this escape sequence, although the C behavior might be implied from the following wording:
