```
{
    public:
        beta()
        {
            cout << " constructor in beta class \\n";
        }
        ~beta()
        {
            cout << " destructor in beta class \\n";
        }
};
int main(void)
{
    clrscr();
    beta b;
    return 0;
}
```

Input-Output:
constructor in alpha class
constructor in beta class
destructor in beta class
destructor in alpha class

# Explanation

In Program 16.12, the class alpha is defined with a constructor and destructor. The statement cout << " constructor in alpha class \\n"; in the body the constructor is to display the string " constructor in alpha class \\n" on the screen while the constructor of the alpha class gets executed. The statement cout << " destructor in alpha class \\n"; in the body the destructor is to display the string " destructor in alpha class \\n" on the screen while the destructor of the alpha class gets executed.

The class beta is derived from the class alpha and it also has a constructor and destructor. The statement cout << "constructor in beta class \\n"; in the body the constructor is to display the string "constructor in beta class \\n" on the screen while the constructor of the beta class gets executed. The statement cout << " destructor in beta class \\n"; in the body the destructor is to display the string "destructor in beta class \\n" on the screen while the destructor of the beta class gets executed.

In the main(), b is declared to be an object of beta type. During the process of its creation, the constructor in the base class (alpha) is executed and then the constructor of the derived class (beta) gets executed. This is evident from the order of display of the strings "constructor in alpha class" and "constructor in beta class" in the output of the program. When the object goes out of scope, the destructor in the derived class beta gets executed and it is followed by the execution of the destructor in the base class alpha. This is evident from the order of display of the strings "destructor in alpha class" and "destructor in beta class'