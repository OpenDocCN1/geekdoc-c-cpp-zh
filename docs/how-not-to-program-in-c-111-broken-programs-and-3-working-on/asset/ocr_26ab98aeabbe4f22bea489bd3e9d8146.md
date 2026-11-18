# Program 95: Sending the Wrong Message

Why does this program generate strange results?

```
1 /**********************************************************************
2 * hello -- write hello using our message system *
3 * to the log file and the screen. *
4 ***********************************************************************/
5 #include <iostream>
6 #include <fstream>
7
8 // The log file
9 std::ofstream log_file("prog.log");
10
11 /**********************************************************************
12 * print_msg_one -- Write a message to the *
13 * given file. *
14 ***********************************************************************/
15 void print_msg_one(
16 // File to write the message to
17 std::ostream out_file,
18
19 // Where to send it
20 const char msg[]
21 ) {
22 out_file << msg << std::endl;
23 }
24
25 /**********************************************************************
26 * print_msg -- send a message to the console *
27 * and to the log file. *
28 ***********************************************************************/
29 void print_msg(
30 const char msg[] // Message to log
31 ) {
32 print_msg_one(std::cout, msg);
33 print_msg_one(log_file, msg);
34 }
35
36 int main()
37 {
38 print_msg("Hello World!");
39 return (0);
40 }
```