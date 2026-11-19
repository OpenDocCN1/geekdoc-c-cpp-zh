```
name = new (char[ARRAY_SIZE]); // acquiring memory for storing
email = new (char[ARRAY_SIZE]); // acquiring memory for storing
strcpy(name, cName); // initialize name
strcpy(email, cEmail); // initialize email
phone = iPhone; // initialize phone
};
virtual ~person() { // Destructor: Deallocate all heap memory.
delete name;
delete email;
};
};
```

```
class container { // A class for nodes of the linked list.
public:
person *plink; // points to a person object
container *next;
container() { // Default Constructor
plink = NULL;
next = NULL;
};
// Constructor initializing plink and next.
container(person *p, container *n) {
plink = p;
next = n;
};
};
```

```
int main() { // Entry point of the program.
container* head = NULL; // Declare head as a local variable of main
// Print a menu for selection
char ch = 'i';
do {
std::cout << "Enter your selection" << endl;
std::cout << "\t:i: insert a new entry" << endl;
std::cout << "\t:d: delete one entry" << endl;
std::cout << "\t:r: delete all entries" << endl;
std::cout << "\t:s: search an entry" << endl;
std::cout << "\t:p: print all entries" << endl;
std::cout << "\t:q: quit" << endl;
std::cin >> ch;
ch = tolower(ch); // Convert any uppercase char to lowercase.
branching(ch, &head); // passing pointer to head pointer
std::cout << endl;
} while (ch != 'q');
```