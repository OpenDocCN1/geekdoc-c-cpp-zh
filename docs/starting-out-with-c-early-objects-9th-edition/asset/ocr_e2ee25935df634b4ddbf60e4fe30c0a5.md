Now write a definition statement for an Account variable that initializes the members with the following data:
Account number: ACZ42137
Account balance: $4512.59
Interest rate: 4%
Average monthly balance: $4217.07

7.28 The following program skeleton, when complete, asks the user to enter the following information about his or her favorite movie:
Name of the movie
Name of the movie's director
The year the movie was released
Complete the program by declaring the structure that holds this information, defining a structure variable, and writing the required individual statements.

```
#include <iostream>
#include <string>
using namespace std;

// Write the structure declaration to hold the movie information.

int main()
{
    // Define the structure variable here.

    cout << "Enter the following information about your "
         << " favorite movie.\n" << "Name: ";
    // Write a statement here that lets the user enter a movie name.
    // Store it in the appropriate structure member.

    cout << "Director: ";
    // Write a statement here that lets the user enter the director's
    // name. Store it in the appropriate structure member.

    cout << "Year of Release: ";
    // Write a statement here that lets the user enter the movie
    // release year. Store it in the appropriate structure member.

    cout << "\nHere is information on your favorite movie:\n";
    // Write statements here that display the information
    // just entered into the structure variable.

    return 0;
}
```

7.29 Write a declaration for a structure named Location, with the following three double member variables: latitude, longitude, and height.

7.30 Write a declaration for a structure named City, which has the members cityName, a string, and position, a Location structure (declared above). Then define a variable named destination that is an instance of the City structure.

7.31 Write assignment statements that store the following information in destination.
city name : Tupelo
latitude : 34.28 // 34.28 degrees north
longitude : -88.77 // 88.77 degrees west
height : 361.0 // feet above sea level