
## From the UNIX documentation:

The device names /dev/rmt0, /dev/rmt4, /dev/rmt8, /dev/rmt12 are the rewinding low density, rewinding high density, non-rewinding low density and non-rewinding high density tape drives respectively.

## From the UNIX documentation for the FED command:

### BUGS

The terminal this program runs on has been stolen.

## From the UNIX documentation for the command TUNEFS (tune file system):

You can tune a file system but you can't tune a fish.

## Program 37: This Program Has a Point

The following program is designed to zero the array data, but sometimes it does something else.

```
1 /********************************************************************
2 * Pointer demonstration. *
3 *********************************************************************/
4 #include <iostream>
5 
6 static int data[16]; // Data to be stored
7 static int n_data = 0; // Number of items stored
8 
9 int main()
10 {
11 int *data_ptr; // Pointer to current item
12 
13 // Zero the data array
14 for (data_ptr = data+16-1;
15 data_ptr >= data;
16 --data_ptr)
17 {
18 *data_ptr = 0;
19 }
20 
21 // Enter data into the array
22 for (n_data = 0; n_data < 16; ++n_data) {
23 std::cout <<
24 "Enter an item or 0 to end: ";
25 std::cin >> data[n_data];
26 
27 if (data[n_data] == 0)
28 break;
29 }
30 
31 // Index for summing
32 int index;
33 
34 // Total of the items in the array
35 int total = 0;
36 
37 // Add up the items in the array
38 for (index = 0; index < n_data; ++index)
39 total += data[index];
40 
41      // Print the total
42      std::cout << "The total is: " <<
43              total << std::endl;
44
45      return (0);
46 }
```

(Next Hint 87. Answer 21.)

A company I worked with had a communications line that would fail every day at exactly 5:00 p.m. Every morning it would automatically start up around 7:00 a.m. Extensive checks of both the hardware revealed nothing. Finally, an engineer was assigned to stay after hours and watch the communications line. That night the problem went away.

The next night the communications went down as usual. The next night the engineer stayed late and the problem went away. After several cycles of this it was determined that the communications line would crash at 5:00 p.m. unless an engineer was watching it.

Finally one night an engineer decided to make a final check of the communications modem before leaving for the day. It was working. He turned out the lights and happened to glance back at the modem. It was dead. Turned on the lights, it came back on. Flipping the light switch on and off he found out that the modem was plugged into a switch wall socket.

Mystery solved. When the staff left for the day, they turned off the lights, killing the modem. When they came in the next day, they turned on the lights. The engineer couldn't find the problem when he pulled his all-nighters because he left the lights on so he could watch the equipment.

The modem was plugged into a regular wall socket, and all communications problems disappeared.

## Program 38: Good Value

This is a piece of obvious code. So what does it really print?

### File: main.cpp

```
1 /********************************
2  * test the check_for_even function.
3  ********************************/
4 #include <iostream>
5 
6 int value = 21; // Value of the system size
7 
8 // Checks global value for even or not.
9 extern void check_for_even(void);
10 
11 int main(void)
12 {
13     check_for_even();
14     std::cout << "Value is " << value << '\n';
15     return (0);
16 }
```

### File: check.cpp

```
1 #include <iostream>
2 
3 // Value of the control system size
4 int value = 30;
5 
6 /************************************
7  * check_for_even -- Check to see if global
8  * value is even.
9  ************************************/
10 void check_for_even(void)
11 {
12     if ((value % 2) == 0)
13         std::cout << "Ok\n";
14     else
15         std::cout << "Value problem\n";
16 }
```

(Next Hint 248. Answer 57.)

## Program 39: Kindergarten Arithmetic Revised

We all know that 1 + 1 = 2 and 1 + 1 + 1 = 3.

Also 1/3 + 1/3 + 1/3 is 3/3 or 1.

The following computer program demonstrates this. But for some reason it doesn't work. Why?

```
1 /********************************************************************
2 * test out basic arithmetic that we learned in *
3 * first grade. *
4 *********************************************************************/
5 #include <iostream>
6
7 int main()
8 {
9 float third = 1.0 / 3.0; // The value 1/3
10 float one = 1.0; // The value 1
11
12 if ((third+third+third) == one)
13 {
14 std::cout <<
15 "Equal 1 = 1/3 + 1/3 + 1/3\n";
16 }
17 else
18 {
19 std::cout <<
20 "NOT EQUAL 1 != 1/3 + 1/3 + 1/3\n";
21 }
22 return (0);
23 }
```

(Next [Hint 113](https://example.com/hint113). [Answer 54](https://example.com/answer54).)

A student had just typed in his first BASIC program and started execution with the RUN command. The computer printed a set of numbers and then proceeded to quickly scroll them off the screen before the poor fellow had a chance to read them.

The student thought for a minute and then asked, "If I type WALK, will it go slower?"

## Program 40: Unbelievable Accuracy

This program is designed to figure the accuracy of the floating-point numbers. The idea is simple. Compute the following until the numbers are equal:

| 1.0 == 1.5 | (1 + 1/2 or 1 + 1/2^1) | (1.1 binary) |
| 1.0 == 1.25 | (1 + 1/4 or 1 + 1/2^2) | (1.01 binary) |
| 1.0 == 1.125 | (1 + 1/8 or 1 + 1/2^3) | (1.001 binary) |
| 1.0 == 1.0625 | (1 + 1/16 or 1 + 1/2^4) | (1.0001 binary) |
| 1.0 == 1.03125 | (1 + 1/32 or 1 + 1/2^5) | (1.00001 binary) |

That will give us the number of digits of accuracy.

This program was run on a PC-class machine with 32-bit floating-point. So how many binary digits would you expect in a 32-bit float format?

This program does not give the right answer. Why?

```
1 /********************************************************************
2 * accuracy test. *
3 * *
4 * This program figures out how many bits *
5 * accuracy you have on your system. It does *
6 * this by adding up checking the series: *
7 * *
8 * 1.0 == 1.1 (binary) *
9 * 1.0 == 1.01 (binary) *
10 * 1.0 == 1.001 (binary) *
11 * ... *
12 * *
13 * Until the numbers are equal. The result is *
14 * the number of bits that are stored in the *
15 * fraction part of the floating point number. *
16 *********************************************************************/
17 #include <iostream>
18
19 int main()
20 {
21 /* two numbers to work with */
22 float number1, number2;
23
24 /* loop counter and accuracy check */
25 int counter;
26 int counter;
number1 = 1.0;
number2 = 1.0;
counter = 0;
while (number1 + number2 != number1) {
    ++counter; // One more bit accurate
    // Turn numbers like 0.1 binary
    // into 0.01 binary.
    number2 = number2 / 2.0;
}
std::cout << counter << " bits accuracy.\n";
return (0);
}

}
```

(Next Hint 352. Answer 73.)

Modern typewriters use what is called a QWERTY keyboard (named for the top row of letters on the keyboard). This is the standard design. You might wonder why this particular layout was chosen. The answer is simple: It was to make typing difficult.

Back in the days of the manual typewriter, the machine makers had a problem. People would type too fast and jam the keys. The solution was to arrange the keys to slow the people down and thus prevent jamming.

A newer standard keyboard layout called the Dvorak keyboard has been created that greatly improves typing speed, but its acceptance has been limited by the fact that so many people already know QWERTY.

## Program 41: A Bit of Trouble

The bit_out goes through a 16-bit value printing out the value of each bit. It generates a graphical representation of the work, but the output looks a little strange. What's happening?

```
1 /********************************************************************
2 * bit test -- Test the routine to print out
3 * the bits in a flag. *
4 ********************************************************************/
5 #include <iostream>
6
7 *********************************************************************
8 * bit_out -- print a graphical
9 * representation of each bit in a
10 * 16 bit word. *
11 *
12 * For example: *
13 * 0x55AF will print -X-X-X-XX-X-XXXX *
14 ********************************************************************/
15 void bit_out(
16 const short int value // Value to print
17 )
18 {
19 // The bit we are printing now
20 short int bit = (1<<16);
21
22 int count; // Loop counter
23
24 for (count = 0; count < 16; ++count)
25 {
26 if ((bit & value) != 0)
27 std::cout << "X";
28 else
29 std::cout << '-'; 
30 bit >>= 1;
31 }
32 std::cout << std::endl;
33 }
34
35 int main()
36 {
37 bit_out(0x55AF);
38 return (0);
39 }
```
