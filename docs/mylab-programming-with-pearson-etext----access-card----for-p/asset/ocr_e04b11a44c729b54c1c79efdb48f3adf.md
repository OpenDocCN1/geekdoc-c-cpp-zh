# SELF-TEST EXERCISES

12. What output will be produced when the following lines are executed (assuming the lines are embedded in a complete and correct program with the proper #include directives)?

```
cout << "*n*";
cout.width(5);
cout << 123
<< "*n*" << 123 << "*n*" << endl;
cout << "*n*" << setw(5) << 123
<< "*n*" << 123 << "*n*" << endl;
```

13. What output will be produced when the following lines are executed (assuming the lines are embedded in a complete and correct program with the proper #include directives)?

```
cout << "*n*" << setw(5) << 123;
cout.setf(ios::left);
cout << "*n*" << setw(5) << 123;
cout.setf(ios::right);
cout << "*n*" << setw(5) << 123 << "*n*" << endl;
```

14. What output will be produced when the following lines are executed (assuming the lines are embedded in a complete and correct program with the proper #include directives)?

```
cout << "*n*" << setw(5) << 123 << "*n*"
<< 123 << "*n*" << endl;
cout.setf(ios::showpos);
cout << "*n*" << setw(5) << 123 << "*n*"
<< 123 << "*n*" << endl;
cout.unsetf(ios::showpos);
cout.setf(ios::left);
cout << "*n*" << setw(5) << 123 << "*n*"
<< setw(5) << 123 << "*n*" << endl;
```

15. What output will be sent to the file stuff.dat when the following lines are executed (assuming the lines are embedded in a complete and correct program with the proper #include directives)?

```
ofstream fout;
fout.open("stuff.dat");
fout << "*n*" << setw(5) << 123 << "*n*"
<< 123 << "*n*" << endl;
fout.setf(ios::showpos);
fout << "*n*" << setw(5) << 123 << "*n*"
<< 123 << "*n*" << endl;
```