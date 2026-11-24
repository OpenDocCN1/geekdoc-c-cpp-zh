name and date of the entry to be updated, then asking AppointmentCalendar to retrieve the entry. Once the entry is found and printed, UserInterface must ask the client which field is to be changed. Here we have a decision to make: Should we let the client change individual fields within the name, time, or date? For now, let's just have the client replace a complete name, time, or date.

We can create a menu of three characters: 'T' for time, 'D' for date, and 'N' for name. Once the client has indicated which field is to be changed, UserInterface prompts for and inputs that field, creates an EntryWithDate, and inserts the revised entry back into the list. At that point, UserInterface asks the client if he or she wants to continue.

# UserInterface (implemented as main)

```
Define input file
AppointmentCalendar calendar(inFile)
Get name and date of entry to change
DO
    IF calendar.IsThere(name, date)
        Set entry to calendar.GetEntry(name, date)
        Set time to calendar.GetTime()
        Print entry
        Set inputCode to GetInputCode()
        SWITCH (inputCode)
            'T' : GetTime()
            'D' : GetDate()
            'N' : GetName()
        EntryWithDate(entry, time, name)
        calendarInsertEntry(entry)
    calendar
    ELSE
        Write "No entry exists with this name and date"
        Ask client to enter 'Y' to continue or 'N' to stop
        Read yesOrNo
        IF toupper(yesOrNo) == 'Y'
            Get name and date of entry to change
    WHILE (toupper(yesOrNo) == 'Y')
    Close inFile
Define outFile
calendar.WriteListToFile(outFile)
Close outFile
```