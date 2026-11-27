```
int main()
{
   string greeting;
   string name("William Smith");

   greeting = "Hello ";
   cout << greeting << name << endl;
   return 0;
}
```

**Program Output**
Hello William Smith

| Definition | Description |
| :--- | :--- |
| `string address;` | Defines an empty string object named address. |
| `string name("William Smith");` | Defines a string object named name, initialized with "William Smith." |
| `string person1(person2);` | Defines a string object named person1, which is a copy of person2. person2 may be either a string object or character array. |
| `string set1(set2, 5);` | Defines a string object named set1, which is initialized to the first five characters in the character array set2. |
| `string lineFull('z', 10);` | Defines a string object named lineFull initialized with 10 'z' characters. |
| `string firstName(fullName, 0, 7);` | Defines a string object named firstName, initialized with a substring of the string fullName. The substring is seven characters long, beginning at position 0. |

Notice in Program 10-16 the use of the = operator to assign a value to the string object. The string class supports several operators, which are described in Table 10-6.

| Supported Operator | Description |
| :--- | :--- |
| `>>` | Extracts characters from a stream and inserts them into the string. Characters are copied until a whitespace or the end of the string is encountered. |
| `<<` | Inserts the string into a stream. |
| `=` | Assigns the string on the right to the string object on the left. |
| `+=` | Appends a copy of the string on the right to the string object on the left. |
| `+` | Returns a string that is the concatenation of the two string operands. |
| `[]` | Implements array-subscript notation, as in name[x]. A reference to the character in the x position is returned. |
| Relational Operators | Each of the relational operators is implemented: < > <= >= == != |