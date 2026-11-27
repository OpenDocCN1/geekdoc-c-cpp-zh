```
cout << "The name of a city: ";
getline(cin, city);

cout << "A physical activity (e.g., jogging, playing handball): ";
getline(cin, activity);

cout << "An animal: ";
getline(cin, animal);

cout << "Food or product you can buy: ";
getline(cin, product);

cout << "An adjective room (e.g., blue one): ";
getline(cin, petname);

cout << "A number between 10 and 50: ";
cin >> age;

cout << "A number between 0 and 15: ";
cin >> kids;

cout << endl;

cout << endl << endl << "My name is " << name << "I live in " << city << " activity:";
cout << "I am " << age << "My name is " << product << "My name is " << activity;
cout << "I have " << kids << "My name is " << animal << "My name is " << petname;
cout << "I will " << petname << "My name is " << activity << "My name is " << endl;
return 0;
}
```

```
Sample Run with User Input Shown in Bold
Enter the following information and I'll tell you a story.
Your name: [Enter]
The name of a city: [Enter]
A physical activity (e.g., jogging, playing handball): [Enter]
An animal: [Enter]
Food or product you can buy: [Enter]
An adjective room (e.g., blue one): [Enter]
A number between 10 and 50: [Enter]
A number between 0 and 15: [Enter]

There once was a person named [Name] who lived in [City].
At the age of [Age], [Name] graduated
from high school and went to work in a potato chip factory.
Every day, [Name] ate [Activity] with [Animal] and [Product].
Every weekend the family and dog ran fast and stayed together.
```

Try running this program with a variety of inputs.
Then try modifying it to make up new stories.