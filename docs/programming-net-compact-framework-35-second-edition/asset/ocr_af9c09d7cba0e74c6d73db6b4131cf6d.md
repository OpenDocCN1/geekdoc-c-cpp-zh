# A.4.3 Hungarian Prefixes for CTS Value Types

The common type system (CTS) defines a set of types that all languages must support to be compatible with .NET. The CTS, which we discussed in detail in Chapter 3, is part of a specification known as the Common Language Specification (CLS). C# supports types outside this specification, most of which are unsigned types. In the .NET documentation, these are marked as “not CLS-compliant.” To enhance code portability, we use only CLS-compliant types, and so Table A.2 includes only CLS-compliant types.

# TABLE A.2: Hungarian Prefixes for Standard Value Types

| .NET Class | C# Alias | Visual Basic .NET Alias | Size (Bytes) | Prefix |
| :--- | :--- | :--- | :--- | :--- |
| System.Boolean | bool | Boolean | 1 | b |
| System.Char | char | Char | 2 | ch |
| System.DateTime | N/A | Date | 8 | date |
| System.Decimal | decimal | Decimal | 16 | dec |
| *Integer Types* | | | | |
| System.Byte | byte | Byte | 1 | byt |
| System.Int16 | short | Short | 2 | sh |
| System.Int32 | Int | Integer | 4 | i |
| System.Int64 | long | Long | 8 | l |
| *Platform-Specific Pointer or Handle Type* | | | | |
| System.IntPtr | N/A | | 4 | iptr<sup>a</sup> |
| *Floating-Point Types* | | | | |
| System.Single | float | Single | 4 | sin |
| System.Double | double | Double | 8 | dbl |
| *Other Type* | | | | |
| System.Guid | N/A | | 16 | guid |

a. In general, we do not use this prefix for IntPtr. Instead, we use the prefix for the type being represented by the IntPtr variable. For example, a Win32 window handle will have a prefix of hWnd instead of iptr. This accomplishes the goal of making our code more readable and reduces the coding errors that arise from misusing variables.