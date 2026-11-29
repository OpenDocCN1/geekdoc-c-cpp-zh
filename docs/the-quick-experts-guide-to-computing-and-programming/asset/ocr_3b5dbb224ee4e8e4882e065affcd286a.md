```
```python
9.    print()
10. #This function stores the user’s choice for the
      tower they wish to enter
11. def whichtower():
12.    tower = ‘’
13.    while tower!=‘1’ and tower!=‘2’:
14.        print(‘Which tower do you want to enter?
           (1 or 2)’)
15.        tower = input()
16.    return tower
17. #This function sets the scene for the chosen
      tower and will randomly assign the chosen tower
      a good or bad wizard
18. def checktower(chosentower):
19.    print(‘You approach the tower...’)
20.    time.sleep(2) #Sets a 2 second delay between
      one message and the next
21.    print(‘It is tall and dark...’)
22.    time.sleep(2)
23.    print(‘An old and imposing wizard suddenly
      appears in front of you, and...’)
24.    print()
25.    time.sleep(2)
26.    nicewizard = random.randint(1, 2) #Randomly
      assigns value 1 or 2 to variable
27. #The if statement below checks to see if the
      chosen tower is the same as the value assigned
      to the nice wizard
```
```