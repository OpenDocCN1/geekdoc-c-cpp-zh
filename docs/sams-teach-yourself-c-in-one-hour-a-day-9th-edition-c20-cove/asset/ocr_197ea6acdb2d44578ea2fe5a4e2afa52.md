| Operator | Description | Example |
| :--- | :--- | :--- |
| `<<` | Inserts a text representation of the bit sequence into the output stream | `cout << fourBits;` |
| `>>` | Inserts a string into the bitset object | `"0101" >> fourBits;` |
| `&` | Performs a bitwise AND operation | `bitset<4> result(fourBits1 & fourBits2);` |
| `|` | Performs a bitwise OR operation | `bitset<4> result(fourBits1 | fourBits2);` |
| `^` | Performs a bitwise XOR operation | `bitset<4> result(fourBits1 ^ fourBits2);` |
| `~` | Performs a bitwise NOT operation | `bitset<4> result(~fourBits1);` |
| `>>=` | Performs a bitwise right shift | `fourBits >>= (2); // Shift two bits to the right` |
| `<<=` | Performs a bitwise left shift | `fourBits <<= (2); // Shift bits two positions left` |
| `[N]` | Returns a reference to the Nth bit in the sequence | `fourBits[2] = 0; // sets the third bit to 0 bool flag = fourBits[2]; // reads the third bit` |