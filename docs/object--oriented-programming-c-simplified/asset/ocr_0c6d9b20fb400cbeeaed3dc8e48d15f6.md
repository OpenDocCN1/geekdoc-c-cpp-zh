```
if(top == -1)
{
    cout << "<STACK IS EMPTY>" << endl;
    exit(0);
}
return st[top--];
}
};
void main ()
{
    stack s;
    int ch, item;
    clrscr( );
    do
    {
    cout << "<STACK DEMO>" << endl << endl;
    cout << "<'1' : PUSH'" << endl;
    cout << "<'2' : POP'" << endl;
    cout << "<'3' : QUIT'" << endl;
    cout << "<'ENTER YOUR CHOICE :=">";
    cin >> ch;
    switch(ch)
    {
    case 1 : cout << "<ENTER THE ITEM :=">";
    cin >> item;
    s.push(item);
    break;
    case 2 : item = s.pop( );
    cout << "<ITEM POPPED >:= "< item << endl;
    break;
    case 3 : cout << "<GOOD BYE>" << endl;
    exit(0);
    break;
    default : cout << "<ERROR>" << endl;
    }
    }while(ch > 1 && ch <= 3);
    getch( );
}
```