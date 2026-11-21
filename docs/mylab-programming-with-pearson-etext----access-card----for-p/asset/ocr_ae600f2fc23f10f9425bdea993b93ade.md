# DISPLAY 11.11 Program Using the StringVar Class (part 2 of 2)

```
45 private:
46 char *value; //pointer to dynamic array that holds the string value.
47 int max_length; //declared max length of any string value.
48 };
49
50
51 <The definitions of the member functions and overloaded operators go here>
52
53 //Program to demonstrate use of the class StringVar.
54
55 void conversation(int max_name_size);
56 //Carries on a conversation with the user.
57
58 int main( )
59 {
60 using namespace std;
61 conversation(30);
62 cout << "End of demonstration.\n";
63 return 0;
64 }
65
66 //This is only a demonstration function:
67 void conversation(int max_name_size)
68 {
69 using namespace std;
70
71 StringVar your_name(max_name_size), our_name("Borg");
72
73 cout << "What is your name?\n";
74 your_name.input_line(cin);
75 cout << "We are "<< our_name << endl;
76 cout << "We will meet again " << your_name << endl;
77 }
```

Memory is returned to the freestore when the function call ends.

Determines the size of the dynamic array

# Sample Dialogue

> What is your name?
> Kathryn Janeway
> We are Borg
> We will meet again Kathryn Janeway
> End of demonstration