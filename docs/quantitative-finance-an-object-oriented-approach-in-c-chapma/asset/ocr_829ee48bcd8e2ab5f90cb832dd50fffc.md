```
#include <iostream>

int main(int argc, char *argv[])
{
    using std::cout;
    using std::endl;

    cout << "Hello World!" << endl;
    cout << "It's a fine day!" << endl;
    return EXIT_SUCCESS;
}
```

# Listing 1.11: Creating local synonyms with using-declarations

If a name from a particular namespace is used frequently, it can be useful to shorten the notation by creating a local synonym with a using-declaration. The program in Listing 1.10 writes some output to the standard output stream std::cout and terminates each output line with std::endl. In Listing 1.11 the two using-declarations create local synonyms for cout and endl within the scope of the function main(), arguably making the program less tedious to code. A similar effect can be achieved with a using-directive, see e.g. Listing 1.1. This has the effect of importing all names in the namespace std into the present context, in this case the entire source file. As Stroustrup (1997) notes, the using-directive is mainly designed to be applied when compiling legacy code that was written before the advent of namespaces; in all other situations it is preferable to be explicit about which names should have local synonyms by applying using-declarations.

Similarly, using-directives can be used to import entire namespaces into a namespace, and using-declarations can be used to import individual names.21 Thus

```
namespace my_namespace {
    using namespace std;
    /* ... */ }
```

means that all names in the namespace std are also in the namespace my_namespace, while

```
namespace my_namespace {
    using std::cout;
    /* ... */ }
```

imports only the name cout.
Lastly, note that namespaces (unlike classes) are open, which means names can be added to a namespace in several namespace declarations — this is in fact what happens for the namespace std in the standard library #include files.

21 Stroustrup (1997) calls this namespace composition and selection, respectively.