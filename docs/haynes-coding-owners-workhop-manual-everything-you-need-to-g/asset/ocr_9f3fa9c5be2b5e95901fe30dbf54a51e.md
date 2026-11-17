element from the dictionary, and on line 7 we tell Python to add a new element with a key of 'John' and value of 5432. The final line of code here displays the dictionary – showing both its keys and values – so you can see the end result with items(’Bob’, ’John’ and ’Mike’.

To find out if a dictionary contains a specific element, we can use the 'in' keyword in combination with a dictionary name and key. This allows us to start building more advanced programs, such as in Listing 69 where we take input from the user to get an employee name, and then display the corresponding phone number:

# LISTING 69:

```
1 employees = {’Bob’: 1234, ’Steve’: 5678, ’Mike’: 9012}
2
3 text = ’’
4
5 while text != ’q’:
6     text = input(’Enter a name, or ’q’ to quit: ’)
7
8     if text in employees:
9         print(employees[text])
10    else:
11        print(’Not found’)
```

Here we start a loop on line 5 that takes input from the user, and ends the loop (and program) when 'q' alone is entered. If the user enters a name (case-sensitive), we check on line 8 to see if it matches a key in the employees' dictionary, using the aforementioned 'in' keyword. If the key is found – i.e. if the user enters 'Bob', 'Steve' or 'Mike', then the corresponding value is displayed. Otherwise the program prints a 'Not found' message.

# A practical example

Given everything we've learnt so far, we can now build a useful little employee directory program, like in Listing 70. One thing we don't know how to do yet is load and save data from the disk – but we're covering that later in the book. For now, we create a couple of 'stub' load and save functions that don't do anything, but remind us that we need to fill them in with working code later. (Using 'XXX' to denote things that need attention is common in coding – it makes it easy to search for these things in your editor.) So here's our fully functional (apart from loading/saving) program. We print a welcome message, ask a user to enter a single-letter command, and then perform the appropriate operation:

# LISTING 70:

```
1 def load_data(filename):
2     print("XXX NOT IMPLEMENTED")
3
4 def save_data(filename):
5     print("XXX NOT IMPLEMENTED")
6
7 employees = {’Bob’: 1234, ’Steve’: 5678, ’Mike’: 9012}
8 text = ’’
9
10 while text != ’q’:
11     print("\n--- Employee Directory Tool 1.0 ---")
12     print("Enter ’f’ to find, ’a’ to add, ’d’ to delete,")
13     print("’l’ to load, ’s’ to save, ’q’ to quit")
14     text = input("Your option: ")
15
16     if(text == ’f’):
17         text = input("Enter name: ")
18         if(text in employees):
19             print("Number:", employees[text])
20     else:
21         print(’Not found’)
22
23     elif(text == ’a’):
24         text = input("Enter new name: ")
25         num = int(input("Enter number: "))
26         employees[text] = num
27
28     elif(text == ’d’):
29         text = input("Enter name: ")
30         if(text in employees):
31             del employees[text]
32     else:
33         print(’Not found’)
34
35     elif(text == ’l’):
36         text = input("Enter filename to load: ")
37         load_data(text)
38
39     elif(text == ’s’):
40         text = input("Enter filename to save: ")
41         save_data(text)
```

Phew – that's our longest program yet! But it's also the most practical, demonstrating many of the things we've covered in a real-world scenario. You should be able to understand it, but there are a couple of things we'll note.