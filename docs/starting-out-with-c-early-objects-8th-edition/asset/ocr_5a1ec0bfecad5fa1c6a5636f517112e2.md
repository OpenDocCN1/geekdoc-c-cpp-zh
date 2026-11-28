```
cout << "Director: ";
getline(cin, movie.director);

cout << "Year of Release: ";
cin >> movie.year;

cout << "\\nHere is information on your favorite movie:\\n";
cout << "Name: " << movie.name << endl;
cout << "Director: " << movie.director << endl;
cout << "Year of Release: " << movie.year << endl;
return 0;
}
```

```
7.29 struct Location
{
    double latitude,
           longitude,
           height;
};
```

```
7.30 struct City
{
    String cityName;
    Location position;
};
City destination;
```

```
7.31 destination.cityName = "Tupelo";
destination.position.latitude = 34.28; // degrees north
destination.position.longitude = -88.77; // degrees west
destination.position.height = 361.0; // ft. above sea level
```

```
7.32 void showRect(Rectangle r)
{
    cout << r.length << endl;
    cout << r.width << endl;
}
```

```
7.33 void getRect(Rectangle &r)
{
    cout << "Width: ";
    cin >> r.width;
    cout << "Length: ";
    cin >> r.length;
}
```

```
7.34 Rectangle getRect() // Function return type is a Rectangle structure
{
    Rectangle r;
    cout << "Width: ";
    cin >> r.width;
    cout << "Length: ";
    cin >> r.length;
    return r;
}
```