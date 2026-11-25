Although this approach works, two major problems arise. First, if the user enters more characters than the size of the buffer, cin writes past the end of the buffer, making the program run improperly and causing security concerns. Second, if the user enters a space, cin treats it as the end of the string and stops writing to the buffer.

To solve these problems, you must call a method of the cin object called getline() with two arguments:

+   The buffer to fill

+   The maximum number of characters to get

The following statement stores user input of up to 18 characters (including null) and stores it in the yum character array:

```
std::cin.getline(yum, 18);
```

The method also can be called with a third argument, the delimiter that terminates input:

```
std::cin.getline(yum, 18, ' ');
```

This statement terminates input at the first space. When the third argument is omitted, the newline character ('\n') is the delimiter.

The BridgeKeeper program in Listing 7.3 asks three famous questions from film, storing them in buffers.

# LISTING 7.3 The Full Text of BridgeKeeper.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:    char name[50];
6:    char quest[80];
7:    char velocity[80];
8:
9:    std::cout << "What is your name? ";
10:   std::cin.getline(name, 49);
11:
12:   std::cout << "What is your quest? ";
13:   std::cin.getline(quest, 79);
14:
15:   std::cout << "What is the velocity of an unladen swallow? ";
16:   std::cin.getline(velocity, 79);
17:
18:   std::cout << "\nName: " << name << "\n";
19:   std::cout << "Quest: " << quest << "\n";
20:   std::cout << "Velocity: " << velocity << "\n";
21:
22:   return 0;
}
```