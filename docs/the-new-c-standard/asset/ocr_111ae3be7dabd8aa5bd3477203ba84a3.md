character. Claims that a particular standard require the combining character to occur before the base character it modifies may be based on a misunderstanding. For instance, ISO/IEC 6937 specifies a single-byte encoding for base characters and a double-byte encoding for some visual combinations of (diacritic + base) Latin letter. These double-byte encodings are presupposed in the sense that they represent a single character; there is no single-byte encoding for the diacritic character, and the representation of the second byte happens to be the same as that of the single-byte representation of the corresponding base character (e.g., 0xC14F represents LATIN CAPITAL LETTER O WITH GRAVE and 0xC16F represents LATIN SMALL LETTER O WITH GRAVE).

# C90

The C90 Standard specified implementation-defined shift states rather than locale-specific shift states.

# C++

The definition of multibyte character, 1.3.8, says nothing about encoding issues (other than that more than one byte may be used). The definition of multibyte strings, 17.3.2.1.3.2, requires the multibyte characters to begin and end in the initial shift state.

# Common Implementations

Most methods for state-dependent encoding are based on ISO/IEC 2022:1994 (identical to the standard ECMA-35 “Character Code Structure and Extension Techniques”, freely available from their Web site, http://www.ecma.ch). This uses a different structure than that specified in ISO/IEC 10646-1. The encoding method defined by ISO 2022 supports both 7-bit and 8-bit codes. It divides these codes up into control characters (known as C0 and C1) and graphics characters (known as G0, G1, G2, and G3). In the initial shift state the C0 and G0 characters are in effect.

Table 243.1: Commonly seen ISO 2022 Control Characters. The alternative values for SS2 and SS3 are only available for 8-bit codes.

| Name | Acronym | Code Value | Meaning |
|---|---|---|---|
| Escape | ESC | 0x1b | Escape |
| Shift-In | SI | 0x0f | Shift to the G0 set |
| Shift-Out | SO | 0x0e | Shift to the G1 set |
| Locking-Shift 2 | LS2 | ESC 0x6e | Shift to the G2 set |
| Locking-Shift 3 | LS3 | ESC 0x6f | Shift to the G3 set |
| Single-Shift 2 | SS2 | ESC 0x4e, or 0x8e | Next character only is in G2 |
| Single-Shift 3 | SS3 | ESC 0x4f, or 0x8f | Next character only is in G3 |

Some of the control codes and their values are listed in Table 243.1. The codes SI, SO, LS2, and LS3 are known as locking shifts. They cause a change of state that lasts until the next control code is encountered. A stream that uses locking shifts is said to use stateful encoding.

ISO 2022 specifies an encoding method; it does not specify what the values within the range used for graphic characters represent. This role is filled by other standards, such as ISO 8859. A C implementation that supports a state-dependent encoding chooses which character sets are available in each state that it supports (the C Standard only defines the character set for the initial shift state).

Table 243.2: An implementation where G1 is ISO 8859-1, and G2 is ISO 8859-7 (Greek).

| Encoded values | 0x62 | 0x63 | 0x64 | 0x0e | 0x6e | 0x1b | 0x6e | 0x0e1 | 0x0e2 | 0x0e3 | 0x0f |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Control character |  |  |  | SO |  | LS2 |  |  |  |  | SI |
| Graphic character | a | b | c | æ |  |  |  | α | β | γ |  |

Having to rely on implicit knowledge of what character set is intended to be used for G1, G2, and so on, is not always satisfactory. A method of specifying the character sets in the sequence of bytes is needed. The

ISO 2022

ISO 8859