# DISPLAY 11.11 Program Using the StringVar Class (part 2 of 2)

```
45        private:
46        char *value; //pointer to dynamic array that holds the string value.
47        int max_length; //declared max length of any string value.
48    };
49
50    <The definitions of the member functions and overloaded operators go here>
51
52    //Program to demonstrate use of the class StringVar.
53
54
55    void conversation(int max_name_size);
56    //Carries on a conversation with the user.
57
58    int main( )
59    {
60        using namespace std;
61        conversation(30);
62        cout << "End of demonstration.\n";
63
64        return 0;
65    }
66
67    //This is only a demonstration function:
68    void conversation(int max_name_size)
69    {
70        using namespace std;
71        StringVar your_name(max_name_size), our_name("Borg");
72
73        cout << "What is your name?\n";
74        your_name.input_line(cin);
75        cout << "We are " << "your_name << endl;
76        cout << "We will meet again " << your_name << endl;
77    }
```

> Memory is returned to the freestore
> when the function call ends.

> Determines the size of the
> dynamic array

# Sample Dialogue

```
What is your name?
Kathryn Janeway
We are Borg
We will meet again Kathryn Janeway
End of demonstration
```