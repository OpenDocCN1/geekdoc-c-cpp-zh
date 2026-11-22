```
ifstream fin;
ofstream fout("write.txt");
fin.open("abc1.txt");
cout<<endl<<"<Reading a Text File"<<endl;
while(!fin.eof())
{
    fin.getline(str,100,'\n');
    cout<<str<<endl;
    fout<<str;
}
fin.close();
}
```

# Output:

```
Reading a Text File
This is the text file created to work with fstream header file in c++.
```

On execution of the UsingTxt.cpp file the content of abc1.txt file, stored in the current directory, are written in the write.txt file which is also stored in the current directory. The content of the abc1.txt file also get printed on console on execution of the UsingTxt.cpp file. Let's recall all you have learned in this chapter.

# Summary

The chapter discussed the concept of datatypes that help you to determine the types of values stored in variables. You also explored the types of datatypes supported in C++. The concepts of operators, which perform operations on variables such as addition and subtraction, and operator overloading are also explored in this chapter. You also learned about the functions, which are reusable units that bind the code required for specific tasks such as addition and subtraction, in detail. The standard library functions and user-defined functions supported in C++ have been explained in detail in this chapter. Then, you explored the concept of constructor, which allows you to initialize an object, and destructor, which allow you to free the resource used by an object, in C++. You also learned about inheritance which is the process of extending the functionalities of existing classes in the new classes. Forms of inheritance supported in C++ are also explained in detail in this chapter. You also learned about the process of obtaining input and displaying output in this chapter. The I/O flags supported in C++ that help you to produce formatted output information are explored in this chapter. At last, you learned how a C++ program works with the text files in this chapter. Let's practice all you have learned in this chapter.

# Review Questions

In this section, answers to the following types of questions are discussed:

+   - True or False
+   - Multiple Choice
+   - Short Answers
+   - Debugging
+   - Programs