# # Older String Types

As mentioned, the desktop versions of the Object Pascal compilers offer support for some older, traditional string types. Some of these string types have been made available also in the mobile compilers starting with Delphi 10.1 Berlin. These older string types include:

+   • The shortString type, which corresponds to the original Pascal language string type. These strings have a limit of 255 characters. Each element of a short string is of type ANSICHAR (a type also available only in desktop compilers). Available on desktop compilers only.

+   • The ANSIString type, which corresponds to variable-length strings. These strings are allocated dynamically, reference counted, and use a copy-on-write technique. The size of these strings is almost unlimited (they can store up to two billion characters!). Also this string type is based on the ANSIChar type. Available on desktop compilers only, given the ANSI representation is specific to Windows.

+   • The WideString type is similar to a 2-bytes Unicode string in terms of representation, is based on the Char type, but unlike the standard string type is doesn't use copy-on-write and it is less efficient in terms of memory allocation. If you wonder why it was added to the language, the reason was for compatibility with string management in Microsoft's COM architecture. Available on desktop compilers only.

+   • UTF8String is a string based on the variable character length UTF-8 format. As I mentioned there is little run-time library support for this type. Available both on desktop and mobile compilers, where it can be used for direct manipulation of UTF8 string data.

+   • RawByteString is an array of characters with no code page set, on which no character conversion is ever accomplished by the system (thus logically resembling a TBytes structure, but allowing some direct string operations that an array of bytes currently lacks). Available both on desktop and mobile compilers, but should be rarely used.

+   • A string construction mechanism allowing you to define a 1-byte string associated with a specific ISO code page, a remnant of the pre-Unicode past, available only on desktop compilers.

Again, all of these string types can be used on desktop compilers, but are available only for backwards compatibility reason. The goal is to use Unicode, TEncoding, and other modern string management techniques whenever possible.