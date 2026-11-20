```
// specification of book 1
strcpy( book1.title, "C++ Programming");
strcpy( book1.author, "Chandi ");
strcpy( book1.subject, "C++ ");
book1.book_id = 64407;
```

```
// book 2 specification
strcpy( book2.title, "Billi");
strcpy( book2.author, "hakita");
strcpy( book2.subject, "Tele");
book2.book_id = 64700;
```

```
// Print book1 info
printbook( book1 );
// Print book2 info
printbook( book2 );
return 0;
}
```

```
void printbook( struct books book ) {
cout << "Booktitle : "<< book.title
<<endl;
cout << "Bookauthor : "<< book.author
<<endl;
cout << "Booksubject : "<< book.subject
<<endl;
cout << "Bookid : "<< book.book_id
<<endl;
}
```

Output:
Booktitle : C++ Programming
Bookauthor : Chandi