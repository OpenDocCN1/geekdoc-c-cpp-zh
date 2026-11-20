```
6.  {
7.      int num
8.
9.  num = 18;
10.
11.     tempNum = 2 * num;
12.
13.     cout << "Num = " << num << ", tempNum = " << tempNum << endl;
14.
15.     return ;
16. }
```

(Note that the numbers 1 to 16 on the left side are not part of the program. We have numbered the statements for easy reference.) This program contains syntax errors. When you compile this program, the compiler produces the following errors. (This program is compiled using Microsoft Visual Studio 2012.)

# ExampleCh2_SyntaxErrors.cpp

```
c:\examplech2_syntaxerrors.cpp(9): error C2146: syntax error : missing ';' before identifier 'num'
c:\examplech2_syntaxerrors.cpp(11): error C2065: 'tempNum' : undeclared identifier
c:\examplech2_syntaxerrors.cpp(13): error C2065: 'tempNum' : undeclared identifier
c:\examplech2_syntaxerrors.cpp(13): error C2536: mismatch in formal parameter list
c:\examplech2_syntaxerrors.cpp(13): error C2568: '<<' : unable to resolve function overload
```

```
c:\program files (x86)\microsoft visual studio
11.0\vc\include\ostream(1037): could be 'std::basic_ostream<Elem,Traits> &std::endl (std::basic_ostream<Elem,Traits> &)'
with [
_Elem=unsigned short,
_Traits=std::char_traits<unsigned short>
]
```

```
c:\program files (x86)\microsoft visual studio
11.0\vc\include\ostream(1027): or 'std::basic_ostream<Elem,Traits> &std::endl (std::basic_ostream<Elem,Traits> &)'
with [
_Elem=wchar_t,
_Traits=std::char_traits<wchar_t>
]
```

```
c:\program files (x86)\microsoft visual studio
11.0\vc\include\ostream(1019): or 'std::basic_ostream<Elem,Traits> &std::endl (std::basic_ostream<Elem,Traits> &)'
with [
_Elem=char,
_Traits=std::char_traits<char>
]
```