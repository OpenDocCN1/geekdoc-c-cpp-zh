```
```cpp
//****************************************************
// DRIVER for AppointmentCalendar problem
// Implements UserInterface class in design
//****************************************************
#include <iostream>
#include <fstream>
#include <cctype>      // For toupper
#include <string>
#include "AppointmentCalendar.h"
using namespace std;

char GetInputCode();
// Prompts for and reads input code
TimeOfDay GetTime();
// Prompts for and reads a time object
Date GetDate();
// Prompts for and reads a date object
Name GetName();
// Prompts for and reads a name object
void GetEntryToChange(Name& name, Date& date);
// Prompts for and reads name and date of object to change

int main ()
{
   ifstream inFile;
   inFile.open("CalendarFile");
   if (!inFile)
   {
      cout << "File not found." << endl;
      return 1;
   }
   char inputCode;
   TimeOfDay time;
   Date date;
   Name name;
   EntryWithDate entry;
   char yesOrNo;
   AppointmentCalendar calendar(inFile);
   GetEntryToChange(name, date);
   do
   {
      if (calendar.IsThere(name, date))
      {
         entry = calendar.GetEntry(name, date);
         TimeOfDay time = entry.GetTime();
         cout << "Entry retrieved." << endl;
         cout << "Time -- " << entry.GetTime().GetHours() << ':'
              << entry.GetTime().GetMinutes() << endl;
```
```