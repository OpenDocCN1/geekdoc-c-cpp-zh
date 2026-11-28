# Program 18-10 (continued)

```
6 #include <sstream>
7 #include <stack>
8 
9 using namespace std;
10 
11 string postfixExpr(istream& inputStream);
12 
13 int main()
14 {
15 string input;
16 cout << "Enter a postfix expression to convert to infix,"
17 << " \n or a blank line to quit the program.";
18 getline(cin, input);
19 while (input.size() != 0)
20 {
21 // Convert string to a string stream
22 istringstream inputExpr(input);
23 cout << "The infix equivalent is "
24 << "postfixExpr(inputExpr) << endl;
25 cout << "Enter another postfix expression: ";
26 getline(cin, input);
27 }
28 return 0;
29 }
30 
31 //************************************************************
32 // Takes an istream that contains a single postfix expression p *
33 // and returns a string representing the infix equivalent of p *
34 //************************************************************
35 string postfixExpr(istream &in)
36 {
37 // Holds intermediate values in computation
38 stack<string> infixStack;
39 // Used to read characters in the expression
40 char ch;
41 // Used to read numbers in the expression
42 int number;
43 // Used to remove infix expressions from the stack
44 string lExpr, rExpr;
45 
46 ch = in.peek();
47 while (ch != EOF)
48 {
49 // If we have a whitespace character skip it and
50 // continue with the next iteration of this loop
51 if (isspace(ch))
52 {
53 ch = in.get();
54 ch = in.peek();
55 continue; // Go back to top of loop
56 }
```