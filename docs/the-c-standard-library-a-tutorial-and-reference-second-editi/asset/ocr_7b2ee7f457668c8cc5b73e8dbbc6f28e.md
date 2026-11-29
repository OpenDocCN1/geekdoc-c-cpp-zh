```
cerr << "~ def value: "
     << c.default_error_condition().value() << endl;
cerr << "~ def msg: "
     << c.default_error_condition().message() << endl;
}
```

```
void processException()
{
    using namespace std;
    try {
        throw; // rethrow exception to deal with it here
    }
    catch (const ios_base::failure& e) {
        cerr << "~ I/O EXCEPTION: " << e.what() << endl;
        processCodeException(e);
    }
    catch (const system_error& e) {
        cerr << "~ SYSTEM EXCEPTION: " << e.what() << endl;
        processCodeException(e);
    }
    catch (const future_error& e) {
        cerr << "~ FUTURE EXCEPTION: " << e.what() << endl;
        processCodeException(e);
    }
    catch (const bad_alloc& e) {
        cerr << "~ BAD ALLOC EXCEPTION: " << e.what() << endl;
    }
    catch (const exception& e) {
        cerr << "~ EXCEPTION: " << e.what() << endl;
    }
    catch (...) {
        cerr << "~ EXCEPTION (unknown)" << endl;
    }
}
```

This allows to handle exceptions as follows:

```
try {
    ...
}
catch (...) {
    processException();
}
```