# Program 18-3 (continued)

```
101 {
102     string item;
103
104     // Get an item to push onto the stack.
105     cin.ignore();
106     cout << "\nEnter an item: ";
107     getline(cin, item);
108     stack.push(item);
109 }
110
111 ////////////////////////////////////////////////
112 // The PopItem function pops an item from the stack *
113 ////////////////////////////////////////////////
114 void popItem(Stack<string>& stack)
115 {
116     string item = "";
117
118     // Pop the item.
119     stack.pop(item);
120
121     // Display the item.
122     if (item != "")
123         cout << item << " was popped.\n";
124 }
```

# Program Output with Example Input Shown in Bold

How big should I make the stack? 3 [Enter]
What do you want to do?
1 - Push an item onto the stack
2 - Pop an item off the stack
3 - Quit the program
Enter your choice: 1 [Enter]
Enter an item: The Adventures of Huckleberry Finn [Enter]
What do you want to do?
1 - Push an item onto the stack
2 - Pop an item off the stack
3 - Quit the program
Enter your choice: 1 [Enter]
Enter an item: All Quiet on the Western Front [Enter]
What do you want to do?
1 - Push an item onto the stack
2 - Pop an item off the stack
3 - Quit the program
Enter your choice: 1 [Enter]
Enter an item: Brave New World [Enter]