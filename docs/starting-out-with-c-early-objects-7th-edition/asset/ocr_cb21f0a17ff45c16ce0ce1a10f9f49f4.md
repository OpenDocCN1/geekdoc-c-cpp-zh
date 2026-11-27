```
cout << "Division " << count << ": $" << div->getBudget()
<< endl;
count++;
} // While total budget requests
// remaining in main office's
// budget.
cout << "Budget requesting done!\n\n";
return 0;
}
```

```
Program Output with Example Input Shown in Bold
Enter the main office's budget: 400000(Enter)
Enter the budget request for Division 1 100000(Enter)
Enter the budget request for Division 2 210000(Enter)
Enter the budget request for Division 3 120000(Enter)
Enter the budget request for Division 4 180000(Enter)
Here are the division budget requests:
Division 1 $ 102000.00
Division 2 $ 214200.00
Division 3 $ 122400.00
Division 4 $ 183600.00
Total Requests $ 619200.00
```

Notice the statement that calls the static function mainoffice.budget();

Calls to static member functions are normally made by combining the function name with the class name and the scope resolution operator (::). However, static member functions have also been defined, by connecting their names to the object with the dot operator. Thus the last output statement of Program 11-3 could be written as

```
cout << division[i].getBudget() << endl;
```

The this pointer cannot be used in a static member function, because static member functions are not called through any instance of their class. Moreover, a static member function cannot access an instance member of its class unless it specifies which instance of the member belongs to. For example, in the class