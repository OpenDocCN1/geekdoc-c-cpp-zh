```
```cpp
});
class UserCommand
{
public:
    UserCommand() {}
};

ostream& operator<<(ostream& ostr, const ComplicatedClass& src);
ostream& operator<<(ostream& ostr, const UserCommand& src);
UserCommand getNextCommand(ComplicatedClass* obj);
void processUserCommand(UserCommand& cmd);
void trickyFunction(ComplicatedClass* obj) throw(exception);

int main(int argc, char* argv[])
{
    // Print the command-line arguments.
    for (int i = 0; i < argc; ++i)
        debugBuf.addEntry(argv[i]);
}

ComplicatedClass obj;
trickyFunction(obj);

// Print the current contents of the debug buffer to cout.
cout << debugBuf;
return 0;
}

ostream& operator<<(ostream& ostr, const ComplicatedClass& src)
{
    ostr << "ComplicatedClass";
    return ostr;
}

ostream& operator<<(ostream& ostr, const UserCommand& src)
{
    ostr << "UserCommand";
    return ostr;
}

UserCommand getNextCommand(ComplicatedClass* obj)
{
    UserCommand cmd;
    return cmd;
}

void processUserCommand(UserCommand& cmd)
{
    // Details omitted for brevity
}

void trickyFunction(ComplicatedClass* obj) throw(exception)
{
    // Trace log the values with which this function starts.
    ostrstringstream ostr;
    ostr << "__func__ << "(): given argument: " << *obj;
    debugBuf.addEntry(ostr.str());

    for (size_t i = 0; i < 100; ++i) {
        UserCommand cmd = getNextCommand(obj);
```
```