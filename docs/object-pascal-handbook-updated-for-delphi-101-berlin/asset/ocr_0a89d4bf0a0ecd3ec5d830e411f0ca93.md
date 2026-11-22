# # Other Types for Strings

While the string data type is by far the most common and largely used type for representing strings, Object Pascal desktop compilers had and still have a variety of string types. Some of these types can be used also on mobile applications, where you can also just use `bytes` directly to manipulate string with a 1-byte representation, as in the application project described in the last section.

While developers who used Object Pascal in the past might have a lot of code based on these pre-Unicode types (or directly managing UTF-8), modern applications really require full Unicode support. Also while some types, like UTF8String, are available in the desktop compilers and also in the mobile ones, their support in terms of RTL is limited. The recommendation is to use plain and standard Unicode strings.

There has been a lot of discussion and criticism about the original lack of native types like AnsiString and UTF8String in the Object Pascal mobile compilers. In Delphi 10.1 Berlin the UTF8String type and the low-level RawByteString type have been officially re-introduced. It is still worth considering that there is almost no other programming language out there that has more than one native or intrinsic string type. Multiple string types are more complex to master, can cause unwanted side effects (like extensive automatic conversion calls that slow down programs), and cost a lot for the maintenance of multiple versions of all of the string management and processing functions.

# ## The UCS4String type

An interesting but little used string type is the UCS4String type, available on all compilers. This is just an UTF32 representation of a string, and no more than an array of UTF32Char elements, or 4-bytes characters. The reason behind this type, as mentioned earlier, is that offers a direct representation of all of the Unicode code points. The obvious drawback is such a string takes twice as much memory than a UTF-16 string (which already takes twice as much as an ANSI string).

Although this data type can be used in specific situations, it is not particularly suited for general circumstances. Also, this types doesn't support copy-on-write nor has any real system functions and procedures for processing it.

Whilst the UCS4String guarantees one UTF32Char per Unicode code point, it cannot guarantee one UTF32Char per grapheme, or “visual character”.