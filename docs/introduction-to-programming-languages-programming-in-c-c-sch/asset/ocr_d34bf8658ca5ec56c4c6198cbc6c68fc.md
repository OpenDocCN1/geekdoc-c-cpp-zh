```
cout << "-----" << endl;
cout << "i: Insert a new entry." << endl;
cout << "d: display all entries." << endl;
cout << "r: remove an entry." << endl;
cout << "q: Quit the program." << endl;
cout << endl << "Please enter your choice (i, d, r, or q) --> ";
```

```
}
void branching(char c) { // branch to chosen function
switch(c) {
case 'i': insert();
break;
case 'd': display_all();
break;
case 'r': remove();
break;
case 'q': cout << endl << "@Exiting the program....." << endl;
cin.get(); //type any key.
break;
default: cout << endl << "@ERROR - Invalid input." << endl;
cout << "@Try again....." << endl;
}
```

```
}
void sub_menu() { // display insertion options
cout << endl << endl << "INSERTION SUB-MENU" << endl;
cout << "---------------------" << endl;
cout << "p: insert a personnel entry." << endl;
cout << "e: insert an employee entry." << endl;
cout << "f: insert a faculty entry." << endl;
cout << "c: insert a consultant entry." << endl;
cout << "q: Quit insertion and back to main menu." << endl;
cout << endl << "Please enter your choice (p, e, f, c, or q) --> ";
}
```

```
// insert() is the umbrella insertion function that calls different
// insertion functions according to the selection in the sub-menu.
void insert() {
char ch;
cout << endl << "@Insertion module............";
do {
sub_menu();
cin >> ch;
ch = tolower(ch);
switch(ch) {
case 'p': if(insert_personnel() != 0)
cout << "@INSERTION FAILED." << endl;
```