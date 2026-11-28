# Table 8-4 Methods for getting a character or substring's position (continued)

| Method | Description |
|---|---|
| `stringVar.IndexOf(ch, start)` | `stringVar` is the name of a `string` variable or is a string expression. The argument `ch` is a character, and the argument `start` is an integer. The method searches `stringVar` for `ch`, starting at the position specified by `start` and going to the end of `stringVar`. If `ch` is found in this portion of `stringVar`, the method returns the integer position of its first occurrence. If `ch` is not found, the method returns -1.

**Example:**
// The following code displays "4"
string str = "chocolate ice cream";
int position = str.IndexOf('o', 3);
if (position != -1)
{
    MessageBox.Show(position.ToString());
}
else
    MessageBox.Show("o was not found."); |
| `stringVar.IndexOf(ch, start, count)` | `stringVar` is the name of a `string` variable or is a string expression. The argument `ch` is a character, the argument `start` is an integer, and the argument `count` is also an integer. The method searches `stringVar` for `ch`, starting at the position specified by `start` and continuing for `count` characters. If `ch` is found in this portion of `stringVar`, the method returns the integer position of its first occurrence. If `substring` is not found, the method returns -1.

**Example:**
// The following code displays "12"
string str = "chocolate ice cream";
int position = str.IndexOf('e', 10, 4);
if (position != -1)
{
    MessageBox.Show(position.ToString());
}
else
    MessageBox.Show("e was not found."); |
| `stringVar.LastIndexOf(substring)` | `stringVar` is the name of a `string` variable or is a string expression. The argument `substring` is also a string expression. If `substring` is found in `stringVar`, the method returns the integer position of `substring`'s last occurrence. If `substring` is not found in `stringVar`, the method returns -1. |