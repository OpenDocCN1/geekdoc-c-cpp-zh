(continued)

| TYPE | SIZE IN BYTES | RANGE OF VALUES |
| :--- | :--- | :--- |
| long | 4 | −2,147,483,648 to 2,147,483,647 |
| unsigned long | 4 | 0 to 4,294,967,295 |
| long long | 8 | −9223372036854775808 to 9223372036854775807 |
| unsigned long long | 4 | 0 to 18446744073709551615 |
| float | 4 | ±3.4x10^38 with approximately 7 digits accuracy |
| double | 8 | ±1.7x10^308 with approximately 15 digits accuracy |
| long double | 8 | ±1.7x10^308 with approximately 15 digits accuracy |

# Literals

I have already used a lot of explicit constants to initialize variables, and in C++, constant values of any kind are referred to as literals. A literal is a value of a specific type, so values such as 23, 3.14159, 9.5e, and true are examples of literals of type int, type double, type float, and type bool, respectively. The literal "Samuel Beckett" is an example of a literal that is a string, but I'll defer discussion of exactly what type this is until Chapter 4. Here's a summary of how you write literals of various types.

| TYPE | EXAMPLES OF LITERALS |
| :--- | :--- |
| char, signed char, or unsigned char | 'A', 'Z', '8', '*' |
| wchar_t | L'A', L'Z', L'8', L'*' |
| Int | -77, 65, 12345, 0x9FE |
| unsigned int | 10U, 64000u |
| long | -77L, 65L, 12345L |
| unsigned long | 5UL, 999999UL, 25uL, 35UL |
| long long | -777LL, 66LL, 123456711 |
| unsigned long long | 55ULL, 9999999999ULL, 885ull, 445ULL |
| float | 3.14f, 34.506F |
| double | 1.414, 2.71828 |
| long double | 1.414L, 2.71828L |
| bool | true, false |