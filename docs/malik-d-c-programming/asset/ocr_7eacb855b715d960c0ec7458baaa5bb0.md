```
cin >> name >> age >> weight >> height;
cout << endl;
//Line 6
//Line 7
cout << "Line 8: Name: " << name << endl;
cout << "Line 9: Age: " << age << endl;
cout << "Line 10: Weight: " << weight << endl;
cout << "Line 11: Height: " << height << endl;
//Line 8
//Line 9
//Line 10
//Line 11
cin.clear(); //Restore input stream; Line 12
cin.ignore(200, '\n'); //Clear the buffer; Line 13
cout << "\nLine 14: Enter name, age, weight, "
<< "and height: "; //Line 14
cin >> name >> age >> weight >> height; //Line 15
cout << endl; //Line 16
cout << "Line 17: Name: " << name << endl; //Line 17
cout << "Line 18: Age: " << age << endl; //Line 18
cout << "Line 19: Weight: " << weight << endl; //Line 19
cout << "Line 20: Height: " << height << endl; //Line 20
return 0; //Line 21
}
```

# Sample Run: In this sample run, the user input is shaded.

```
Line 5: Enter name, age, weight, and height: Sam 35 q56 6.2
Line 8: Name: Sam
Line 9: Age: 35
Line 10: Weight: 0
Line 11: Height: 0
Line 14: Enter name, age, weight, and height: Sam 35 156 6.2
Line 17: Name: Sam
Line 18: Age: 35
Line 19: Weight: 156
Line 20: Height: 6.2
```

The statements in Lines 1, 2, 3, and 4 declare the variables name, age, weight, and height, and also initialize the variable age, weight, and height. The statement in Line 5 prompts the user to enter a person's name, weight, and height. The statement in Line 6 inputs these values into variables name, age, weight, and height, respectively.

As in Example 3-8, when the cin statement tries to input q56 into weight, it enters the fail statement. The statement in Line 12 restores the input stream by using the function clear, and the statement in Line 13 ignores the rest of the input. The statement in Line 14 again prompts the user to input a person's name, age, weight, and height; the statement in Line 15 stores these values in name, age, weight, and height, respectively. Next, the statements in Lines 17 to 20 output the values of name, age, weight, and height.