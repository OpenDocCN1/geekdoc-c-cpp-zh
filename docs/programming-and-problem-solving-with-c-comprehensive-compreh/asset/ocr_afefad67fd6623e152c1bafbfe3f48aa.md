```
while (count <= 10)
{
  cin >> value;
  sum = sum + value;
  count++;
}
do
{
  GetAnswer(letter);
  PutAnswer(letter);
} while (letter != 'N');
for (count = 1; count <= numSales; count++)
  cout << '*';;
for (count = 10; count >= 1; count--)
{
  inFile >> dataItem;
  outFile << dataItem << ' ' << count << endl;
}
switch (color)
{
  RED : cout << "Red";
        break;
  ORANGE : cout << "Orange";
           break;
  YELLOW : cout << "Yellow";
           break;
  GREEN :
  BLUE :
  INDIGO :
  VIOLET : cout << "Short visible wavelengths";
           break;
  WHITE :
  BLACK : cout << "Not valid colors";
          color = NONE;
}
```

# ## Appendix G More on Floating-Point Numbers

We have used floating-point numbers off and on since we introduced them in *Chapter 2*, but we have not examined them in depth. Floating-point numbers have special properties when used on the computer. In this appendix we consider them in detail.

# ### G.1 Representation of Floating-Point Numbers

Let's assume we have a computer in which each memory location is the same size and is divided into a sign plus five decimal digits. When a variable or constant is defined, the location assigned to it consists of five digits and a sign.