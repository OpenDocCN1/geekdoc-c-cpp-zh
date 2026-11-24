```
void UserInterface::CloseDoors(ofstream& outFile)
{
    float weight = plane.GetTotalWeight();
    cout << "Weight = " << weight << endl;
    float FoFg = plane.GetCenterOfGravity();
    cout << "Center of Gravity: " << CoFG << endl;
    if (weight > 14400)
        throw TooHeavy();
    else if (CoFG < 307 && CoFG <= 321)
        throw CoFGwrong();
    else
        plane.WriteNamesOnBoard(outFile);
}
```

Testing: We must now write a test driver that sets all this activity in motion. The driver will need to prompt for and enter the number of crew members and the number of passengers. The gate agent must be told to enter the closet and fuel, the crew, and the passengers, and then to close the doors. All of these tasks must be done within a try-catch structure. Recall that there are three possible exceptions: RowOverflow, TooHeavy, and CoFGwrong. Here we have the handlers in the main driver, which is shown next:

```
#include <iostream>
#include "UserInterface.h"
#include <fstream>
#include namespace std;
int main()
{
    UserInterface gateAgent;
    ofstream outFile;
    int crew; // Number of crew members
    int passengers; // Number of passengers
    outFile.open("PassengerList");
    cout << "Enter number of crew members" << endl;
    cin >> crew;
    cout << "Enter number of passengers" << endl;
    cin >> passengers;
    try
    {
        gateAgent.InputClosetAndFuel();
        for (int number = 1; number <= crew; number++)
            gateAgent.InputCrew();
        for (int number = 1; number <= passengers)
            gateAgent.InputPassenger();
        gateAgent.CloseDoors(outFile);
    }
    catch (TooHeavy)
        cout << "Cancel flight: Weight is too heavy" << endl;
}
```