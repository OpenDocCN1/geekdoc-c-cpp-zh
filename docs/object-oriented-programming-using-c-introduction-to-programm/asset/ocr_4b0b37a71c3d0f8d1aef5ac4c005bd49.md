```
```cpp
void Driver::showDriver()
{
   enum Gender {MALE = 0, FEMALE};
   enum Age (YOUNG = 0, OLD);
   cout << "ID #" << idNum << " Name: " << lastName <<
      " Gender: ";
   if(genderCode == MALE)
      cout << "Male ";
   else
      cout << "Female ";
   if(ageCode == YOUNG)
      cout << "Not over 25";
   else
      cout << "Over 25";
   cout << endl;
}
```
```

+   5. Write a main() function that declares one Driver object of each type (a younger and older male and a younger and older female) by using the 0 and 1 codes. Then show the four objects to confirm that the assignments were made correctly. Add a return statement and closing brace for the function.

```
```cpp
int main()
{
   Driver firstDriver(222, "Wallace", 0, 0),
      secondDriver(333, "Parker", 0, 1),
      thirdDriver(444, "Larson", 1, 0),
      fourthDriver(555, "Hernandez", 1, 1);
   firstDriver.showDriver();
   secondDriver.showDriver();
   thirdDriver.showDriver();
   fourthDriver.showDriver();
   return 0;
}
```
```

+   6. Save the file as Driver.cpp. Compile and run the program. The output looks like Figure 14-36.

![](bbox=[0.19, 0.76, 0.8, 0.89])

Figure 14-36 Output of Driver.cpp program