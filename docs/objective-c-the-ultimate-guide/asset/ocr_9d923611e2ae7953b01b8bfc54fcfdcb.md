# BIT FIELDS

Bit Fields allow data to be packed into a structure. This is especially helpful when memory or data storage is limited.

Packing several objects into a machine word, such as, 1 bit flags can be compacted.

External file formats can be read in if they are not standard. As an example, consider 9-bit integers.

We may achieve this in an Objective-C structure declaration by putting: bit length after the variable. As an example,

```
struct packed_struct {
    unsigned int f1:1;
    unsigned int f2:1;
    unsigned int f3:1;
    unsigned int f4:1;
    unsigned int type:4;
    unsigned int my_int:9;
} pack;
```

The packed_struct, in this case, has six members: Four 1-bit flags f1..f3, a 4 bit type, and a 9-bit my_int

The bit mentioned above fields are automatically packed as compactly as feasible by Objective-C, provided the field's maximum length is less than or equal to the computer's integer word length. If this is not the case, specific compilers may allow for field memory overlap, while others may store the next field in the following word.

# PREPROCESSORS IN OBJECTIVE-C

The Objective-C Preprocessor is a distinct step in the compilation process, not part of the compiler. An Objective-C Preprocessor is just a text replacement tool that informs the compiler to perform the necessary preprocessing before actual compilation. The Objective-C Preprocessor will be referred to as the OPCP.

A pound sign (#) precedes all preprocessor commands. It must be the first non-blank character, and a preprocessor directive should begin in the first column for readability. The section that follows lists all of the key preprocessor directives.