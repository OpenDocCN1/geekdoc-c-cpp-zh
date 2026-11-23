# FIGURE 6-15 Class-based version of the checkout-line simulation

```
```cpp
/* File: CheckoutLineClass.cpp
 * This program duplicates the CheckoutLine program from Chapter 5,
 * but embeds the entire program in a class definition.
 */
#include <iostream>
#include <iomanip>
#include "queue.h"
#include "random.h"
using namespace std;

/* Constants */
const double ARRIVAL_PROBABILITY = 0.05;
const int MIN_SERVICE_TIME = 5;
const int MAX_SERVICE_TIME = 15;
const int SIMULATION_TIME = 2000;

/*
 * Class: CheckOutLineSimulation
 * This class encapsulates the code and data for the simulation.
 */
class CheckOutLineSimulation {
public:
   void runSimulation() {
      ... same as in Figure 5-5 ...
   }
   void printReport() {
      ... same as in Figure 5-5 ...
   }
private:
   int nServed;          /* Number of customers served */
   int totalWait;        /* Sum of all customer waiting times */
   int totalLength;      /* Sum of the queue length at each time step */
};

/* Main program */
int main() {
   CheckOutLineSimulation simulation;
   simulation.runSimulation();
   simulation.printReport();
   return 0;
}
```
```