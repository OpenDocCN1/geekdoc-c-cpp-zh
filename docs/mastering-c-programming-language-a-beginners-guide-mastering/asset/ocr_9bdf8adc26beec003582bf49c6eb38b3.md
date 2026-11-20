# TABLE 3.1 Numeric Types

| Type | Size (in bits) | Format | Minimum Value | Maximum Value | Literal Suffix | Sig. Digits |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| BYTE | 8 | Signed integer | -128 | +127 | | 2+ |
| UBYTE | 8 | Unsigned integer | 0 | +255 | | 2+ |
| SHORT | 16 | Signed integer | -32,768 | +32,767 | | 4+ |
| USHORT | 16 | Unsigned integer | 0 | 65,535 | | 4+ |
| INTEGER | 32 | Signed integer | -2,147,483,648 | +2,147,483,647 | %, l | 9+ |
| UINTEGER | 32 | Unsigned integer | 0 | 4,294,967,295 | ul | 9+ |
| LONG | [*] | Signed integer | [*] | [*] | & | [*] |
| ULONG | [*] | Unsigned integer | [*] | [*] | & | [*] |
| LONGINT | 64 | Signed integer | -9,223,372,036,854,775,808 | +9,223,372,036,854,775,807 | ll | 18+ |
| ULONGLONG | 64 | Unsigned integer | 0 | +18,446,744,073,709,551,615 | ull | 19+ |
| SINGLE | 32 | Floating point | [*]+/-1.401 298 E-45 | [*]+/-3.402 823 E+38 | l, f | 6+ |
| DOUBLE | 64 | Floating point | [*]+/-4.940 656 458 412 465 E-324 | [*]+/-1.797 693 134 862 316 E+308 | # | 15+ |