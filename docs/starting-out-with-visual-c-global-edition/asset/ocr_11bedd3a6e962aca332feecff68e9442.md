# Table 8-3 Some of the substring-searching methods (continued)

| Method | Description |
| :--- | :--- |
| `stringVar.EndsWith(substring)` | `stringVar` is the name of a string variable or is a string expression. The argument `substring` is also a string. The method returns true if `stringVar` ends with the string `substring` or false otherwise.
Example:
// The following code displays "The string ends with cream."
string str = "chocolate ice cream";
if (str.EndsWith("cream"))
{
    MessageBox.Show("The string ends " +
    "with cream.");
} |

The methods shown in Table 8-3 let you know whether a specified substring is found within a string. Sometimes you also want to know the position of the substring. When that is the case, you can use one of the `IndexOf` or `LastIndexOf` methods shown in Table 8-4. Note that each method in Table 8-4 returns an int.

# Table 8-4 Methods for getting a character or substring's position

| Method | Description |
| :--- | :--- |
| `stringVar.IndexOf(substring)` | `stringVar` is the name of a string variable or is a string expression. The argument `substring` is also a string. If `substring` is found in `stringVar`, the method returns the integer position of `substring`'s first occurrence. If `substring` is not found in `stringVar`, the method returns -1.
Example:
// The following code displays "10"
string str = "chocolate ice cream";
int position = str.IndexOf("ice");
if (position != -1)
{
    MessageBox.Show(position.ToString());
}
else
{
    MessageBox.Show("Ice was not found.");
} |
| `stringVar.IndexOf(substring, start)` | `stringVar` is the name of a string variable or is a string expression. The argument `substring` is a string, and the argument `start` is an integer. The method searches `stringVar` for `substring`, starting at the position specified by `start` and going to the end of `stringVar`. If `substring` is found in this portion of `stringVar`, the method returns the integer position of its first occurrence. If `substring` is not found, the method returns -1. |