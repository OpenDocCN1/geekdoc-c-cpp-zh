+   6 Requires: cat shall be a catalog obtained from open() and not yet closed.
+   7 Effects: Releases unspecified resources associated with cat.
+   8 Remarks: The limit on such resources, if any, is implementation-defined.

# 22.4.7.2 Class template messages_byname

```
namespace std {
template <class charT>
class messages_byname : public messages<charT> {
public:
typedef messages_base::catalog catalog;
typedef basic_string<charT> string_type;

explicit messages_byname(const char*, size_t refs = 0);
explicit messages_byname(const string&, size_t refs = 0);
~messages_byname();
protected:
};
}
```

# 22.4.8 Program-defined facets

+   1 A C++ program may define facets to be added to a locale and used identically as the built-in facets. To create a new facet interface, C++ programs simply derive from locale::facet a class containing a static member: static locale::id id.

+   2 [Note: The locale member function templates verify its type and storage class. — end note]

+   3 [Example: Traditional global localization is still easy:
+   #include <iostream>
+   #include <locale>
+   int main(int argc, char** argv) {
+   using namespace std;
+   locale::global(locale("")); // set the global locale
+   cin.imbue(locale()); // imbue it on all the std streams
+   cout.imbue(locale());
+   cerr.imbue(locale());
+   wcin.imbue(locale());
+   wcout.imbue(locale());
+   wcerr.imbue(locale());
+   return MyObject(argc, argv).doit();
+   }
+   ]

+   4 [Example: Greater flexibility is possible:
+   #include <iostream>
+   #include <locale>
+   int main() {
+   using namespace std; // the user's preferred locale
+   cin.imbue(locale(""));
+   }
+   ]

§ 22.4.8