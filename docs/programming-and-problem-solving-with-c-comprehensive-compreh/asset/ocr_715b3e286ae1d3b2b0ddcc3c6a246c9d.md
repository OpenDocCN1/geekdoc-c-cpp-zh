```
```
// Knowledge responsibilities
float GetTotalWeight();
// Returns total weight
float GetCenterOfGravity();
// Calculates and returns center of gravity

// Action responsibilities
void SetClosetAndFuel(float closetWgt, float fuel);
// Post: Closet weight and fuel weight have been added to the total
// weight;
// moment and fuel moment have been added to total moment
void InsertPassenger(Name initName, float pWeight, float bWeight,
// Post: Name and role inserted into list;
// Passenger and baggage weight have been added to total weight;
// Passenger and baggage moment have been added to total moment
void InsertCrew(Name initName, float cWeight);
// Post: Name and role inserted into list;
// Crew weight added to total weight;
// Crew moment added to total moment
void WriteNamesOnBoard(ofstream& outFile);
// Post: Names and role of all on board written to outFile

private:
float weight; // Running weight
float moment; // Running moments
GList<People> list; // List of people on board
// (People specialization of GList template)
};
```
```

We need two auxiliary arrays to help with the calculations. First, we need a one-dimensional array to hold the number of people assigned to each row. Let's call it row and initialize the values to 0. Second, we need a parallel array that holds the distance each row is located from the front of the plane. Let's call this array rowDistance.

We also need to define certain constants, such as weight of the empty plane, moment of the empty plane, and weight of a gallon of fuel. We find these values in the plane's manual.

Here, then, are the declarations that go in the front of the implementation file:

```
```
const float EMPTY_WEIGHT = 9887.0; // Weight of empty airplane
const float EMPTY_MOMENT = 3153953.0; // Moment of empty airplane
const float FUEL_WEIGHT = 6.7; // Fuel weight per gallon
static int rows[4] = {0, 0, 0, 0}; // Number in row
static int rowDistance[4] = {219, 265, 295, 341}; // Distance of row
```
```

The constructor needs to initialize weight to EMPTY_WEIGHT and moment to EMPTY_MOMENT. The algorithm GetTotalWeight returns the weight, and GetCenterOfGravity returns the moment divided by the weight. SetClosetAndFuel is more complex, so we decide to write the algorithm first, based on the fuel moments in the manual.

# SetClosetAndFuel (In: closetWgt, fuel)