```
22: {
23:     +value;
24:     return *this;
25: }
26:
27: const Counter Counter::operator++(int) // postfix
28: {
29:     Counter temp(*this);
30:     +value;
31:     return temp;
32: }
33:
34: int main()
35: {
36:     Counter c;
37:     std::cout << "The value of c is " << c.getValue()
38:         << std::endl;
39:     c++;
40:     std::cout << "The value of c is " << c.getValue()
41:         << std::endl;
42:     ++c;
43:     std::cout << "The value of c is " << c.getValue()
44:         << std::endl;
45:     Counter a = ++c;
46:     std::cout << "The value of a: " << a.getValue();
47:     std::cout << " and c: " << c.getValue() << std::endl;
48:     a = c++;
49:     std::cout << "The value of a: " << a.getValue();
50:     std::cout << " and c: " << c.getValue() << std::endl;
51:     return 0;
52: }
```

This program overloads the prefix and postfix increment operators and uses them in several statements:

The value of c is 0
The value of c is 1
The value of c is 2
The value of a: 3 and c: 3
The value of a: 3 and c: 4

The postfix operator is declared on line 11 and implemented on lines 27-32. Note that the int parameter in the function declaration on line 27 is not used in any fashion. It isn't even given a variable name.