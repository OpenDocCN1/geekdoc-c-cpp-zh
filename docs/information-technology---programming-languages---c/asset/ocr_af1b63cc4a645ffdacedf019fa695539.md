```
typedef basic_fstream<wchar_t> wfstream;

template <class state> class fpos;
typedef fpos<char_traits<char>::state_type> streampos;
typedef fpos<char_traits<wchar_t>::state_type> wstreampos;
}
```

+   1. Default template arguments are described as appearing both in <iosfwd> and in the synopsis of other headers but it is well-formed to include both <iosfwd> and one or more of the other headers.293)
+   2. [ Note: The class template specialization basic_ios<charT,traits> serves as a virtual base class for the class templates basic_istream, basic_ostream, and class templates derived from them. basic_iostream is a class template derived from both basic_istream<charT,traits> and basic_ostream<charT,traits>.
+   3. The class template specialization basic_streambuf<charT,traits> serves as a base class for class templates basic_stringbuf and basic_filebuf.
+   4. The class template specialization basic_istream<charT,traits> serves as a base class for class templates basic_istringstream and basic_ifstream.
+   5. The class template specialization basic_ostream<charT,traits> serves as a base class for class templates basic_ostringstream and basic_ofstream.
+   6. The class template specialization basic_iostream<charT,traits> serves as a base class for class templates basic_stringstream and basic_fstream.
+   7. Other typedefs define instances of class templates specialized for char or wchar_t types.
+   8. Specializations of the class template fpos are used for specifying file position information.
+   9. The types streampos and wstreampos are used for positioning streams specialized on char and wchar_t respectively.
+   10. This synopsis suggests a circularity between streampos and char_traits<char>. An implementation can avoid this circularity by substituting equivalent types. One way to do this might be
+   	template<class stateT> class fpos { ... }; // depends on nothing
+   	typedef ... _STATE; // implementation private declaration of stateT
+   	typedef fpos<_STATE> streampos;
+   	template<> struct char_traits<char> {
+   		typedef streampos
+   		pos_type;
+   	}
+   — end note]

# 27.4 Standard iostream objects [iostream.objects]

# 27.4.1 Overview [iostream.objects.overview]

# Header <iostream> synopsis

293) It is the implementation's responsibility to implement headers so that including <iosfwd> and other headers does not violate the rules about multiple occurences of default arguments.