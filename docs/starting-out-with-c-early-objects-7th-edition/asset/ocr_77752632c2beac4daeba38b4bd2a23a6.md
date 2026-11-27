# a bookInfo structure.

bookInfo booklist[20];

Each element of the array may be accessed through a subscript. For example, booklist[0] is the first structure in the array, booklist[1] is the second, and so forth. Because members of structures are public by default, you do not need to use a function, as you do with class objects, to access them. You can access a member of any structure in the array by writing the name of the array, followed by the subscript in brackets, followed by the dot operator and the member name after the subscript. For example, the following expression refers to the title member of booklist[5]:

```
booklist[5]
```

The following loop steps through the array, displaying the information stored in each element:

```
for (int index = 0; index < 20; index++)
{
   cout << booklist[index].title << endl;
   cout << booklist[index].author << endl;
   cout << booklist[index].publisher << endl;
   cout << booklist[index].price << endl << endl;
}
```

Because the members title, author, and publisher are string objects their individual elements can be accessed as well. The following statement displays the first character of the title member of booklist[10]:

```
cout << booklist[10].title[0];
```

And the following statement stores the character 't' in the fourth position of the publisher member of booklist[2]:

```
booklist[2].publisher[3] = 't';
```

Program 8-30 is a modification of Program 8-13 that calculates and displays payroll information for a set of employees. The original program used