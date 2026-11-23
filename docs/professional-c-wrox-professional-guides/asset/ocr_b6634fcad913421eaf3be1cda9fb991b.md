```
template<typename T1>
static void logHelper(ofstream& ofs, const T1& t1)
{
    ofs << t1;
}
template<typename T1, typename... Tn>
static void logHelper(ofstream& ofs, const T1& t1, const Tn&... args)
{
    ofs << t1;
    logHelper(ofs, args...);
}

static const char* msDebugFileName;
const char* Logger::msDebugFileName = "debugfile.out";

#define log(...) Logger::log(__func__, " : ", __VA_ARGS__)
#else
#define log(...)
#endif

class ComplicatedClass
{
public:
    ComplicatedClass() {}
};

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
#ifdef DEBUG_MODE
    // Print the command-line arguments to the trace
    for (int i = 0; i < argc; i++) {
        log(argv[i]);
    }
#endif

    ComplicatedClass obj;
    trickyFunction(obj);
    // Rest of function not shown
    return 0;
}

ostream& operator<<(ostream& ostr, const ComplicatedClass& src)
{
    ostr << "ComplicatedClass";
    return ostr;
}
```