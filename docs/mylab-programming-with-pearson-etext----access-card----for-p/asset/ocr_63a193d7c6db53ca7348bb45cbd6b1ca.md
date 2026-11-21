# DISPLAY 6.8 Editing a File of Text (part 2 of 2)

```
23             cout << "Input file opening failed.\n";
24             exit(1);
25         }
26         fout.open("cplusad.dat");
27         if (fout.fail( ))
28         {
29             cout << "Output file opening failed.\n";
30             exit(1);
31         }
32         add_plus_plus(fin, fout);
33         fin.close( );
34         fout.close( );
35         cout << "End of editing files.\n";
36         return 0;
37     }
38
39     void add_plus_plus(ifstream& in_stream, ofstream& out_stream)
40     {
41         char next;
42         in_stream.get(next);
43         while ( ! in_stream.eof( ) )
44         {
45             if (next == 'C')
46             { out_stream << "C++";
47             else
48             out_stream << next;
49             in_stream.get(next);
50         }
51     }
```

cad.dat
(Not changed by program.)

C is one of the world's most modern programming languages.
There is no language as versatile as C, and C is fun to use.

cplus.dat
(After program is run.)

C++ is one of the world's most modern programming languages.
There is no language as versatile as C++, and C++ is fun to use.

# Screen Output

Begin editing files.
End of editing files.