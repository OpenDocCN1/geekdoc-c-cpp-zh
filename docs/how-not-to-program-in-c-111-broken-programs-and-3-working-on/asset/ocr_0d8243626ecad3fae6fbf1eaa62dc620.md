```
41 public:
42 // Print a floating point number
43 void print_it(
44 float_value // The value to print
45 )
46 {
47 std::cout <<
48 "Der (float=" << value << "\\n";
49 };
50 };
51 int main()
52 {
53 der a_var; // A class to play with
54 // Print a value using der::print_it(float)
55 a_var.print_it(1.0);
56 // Print a value using base::print_it(int)
57 a_var.print_it(2);
58 return (0);
59 }
```

# (Next Hint 330. Answer 58.)

The original version of the UNIX mt command had a unusual error message that appeared when it couldn't understand a command:

```
mt -f /dev/rst8 funny
mt: Can't grok "funny"
```

For those unfamiliar with Robert Heinlein's Stranger in a Strange Land, grok is a Martian term for understand.

This term did not transfer well to other countries. One German programmer went nuts trying to find "grok" in his English/German dictionary.