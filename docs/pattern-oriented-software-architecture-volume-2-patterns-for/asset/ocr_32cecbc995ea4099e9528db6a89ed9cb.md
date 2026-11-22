Our Component_Configurator implementation uses the following explicit dynamic linking API, based on the wrapper facade (47) defined in ACE [Sch97]:

```
class DLL {
    // This wrapper facade defines a portable interface to
    // program various DLL operations. The OS::*>
    // methods are lower-level wrapper facades that
    // encapsulate the variation among explicit dynamic
    // linking APIs defined on different operating
    // systems.
    public:
    // Opens and dynamically links the DLL <dll_name>.
    DLL (const string &dll_name)
    handle_ = OS::dlopen (dll_name.c_str ());
    }

    // Unlinks the DLL opened in the constructor.
    ~DLL () { OS::dlclose (handle_); }

    // If <symbol_name> is in the symbol table of the DLL
    // return a pointer to it, else return 0.
    void *symbol (const string &symbol_name)
    return OS::dlsym (handle_, symbol_name.c_str ());
    }

    private:
    // Handle to the dynamically linked DLL.
    HANDLE handle_;
};

```

To illustrate how a component configurator can use this API, consider the directive used to configure a Time_Server component shown in implementation activity 3.2 (86). In this example the component configurator performs seven steps:

+   1 It creates a DLL object and passes the 'cristian.dll' string to its constructor.
+   
+   2 The cristian.dll DLL is then linked into the application's address space dynamically via the OS::dlopen() method called in the DLL class constructor.
+   
+   3 The component configurator next passes the string 'make_Time_Server()' to the symbol() method of the DLL object.
+   
+   4 This method uses the OS::dlsym() method to locate the make_Time_Server entry in the symbol table of the cristian.dll DLL and returns a pointer to this factory function.