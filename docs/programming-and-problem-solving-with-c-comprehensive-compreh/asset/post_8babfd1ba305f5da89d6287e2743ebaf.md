
| minutes | ProcessAClient | int |
|---|---|---|
|cost | ProcessAClient | float |
|numberOfJobs | ProcessAClient | int |

Now let's look at the types of the variables in the context of the expressions in which they are used. We show each expression rewritten as a comment where we've replaced the variable names with their types.

```
ProcessAClient::...totalTime, hourlyRate)        // Here's ProcessAClient:
time = hours * 60 + minutes + time;              // int+int/int+int+int
cost = time / 60 * hourlyRate;                   // float-int/int*float
totalTime = totalTime + time;                    // int-int/int
```

The calculations of time and totalTime are okay, but the calculation of cost will give the wrong answer. The first int value (time) must be cast to a float for the calculations to be accurate. We should also change the int constant 60 to the float constant 60.0.

Next we look at PrintResults:

```
PrintResults(numberOfBills, totalMinutes, hourlyRate)
    cout << "The total amount billed this month is "
         << totalMinutes / 60 * hourlyRate << endl;
         // int/int*float
    cout << "Average time worked per job is "
         << totalMinutes / numberOfBills / 60 << endl;
         // int/int/int
    cout << "Average customer bill is "
         << totalMinutes / 60 * hourlyRate / numberOfBills
         << endl;
         // int/int*float/int
```

There are problems in all three of these expressions. For starters, totalMinutes is an int parameter. The first statement in the function should declare a local float variable and set it to the argument cast as a float. The expressions should all be written using this local variable. We should also use 60.0 instead of 60, and explicitly cast numberOfBills to float.

Now the modules can be converted to C++ and the program tested. If we had not looked at these two possible problem areas in advance, we would have spent much time trying to decipher why the output was wrong. Here is the code:

```cpp
// Program LawnCare calculates and writes the bills for a lawn care
// service company. The names of the input and output files are
// prompted for and read from the keyboard.
//**************************************************************************
#include <iostream>
#include <fstream>
#include <string>
#include <iomanip>

using namespace std;

// Function prototypes
void OpenFiles(ifstream& inFile, ofstream& outFile);
// OpenFiles reads in the names of the input file and the
// output file and opens them for processing
void ProcessClients(ifstream& inFile, ofstream& outFile,
                    float hourlyRate);
// ProcessClients writes bills for all of the clients
// whose records are on inFile
void ProcessAClient(ifstream& inFile, ofstream& outFile,
                    int& totalTime, float hourlyRate);
// ProcessAClient writes the bill for one client
void GetAndPrintAddress(ifstream& inFile, ofstream& outFile);
// GetAndPrintAddress reads the address from inFile and
// prints it on outFile
void PrintResults(int numberOfBills, int totalMinutes,
                  float hourlyRate);
// PrintResults prints average time per job,
// and average bill total billed, average time per job

int main ()
{
    float hourlyRate;
    ifstream inFile;
    ofstream outFile;
    OpenFiles(inFile, outFile);
    if (!inFile || !outFile)
    {
        cout << "Error opening files " << endl;
        return 1;
    }

    cout << "Enter hourly rate." << endl;
    cin >> hourlyRate;
    ProcessClients(inFile, outFile, hourlyRate);
    inFile.close();
    outFile.close();

    return 0;
}

//************************
void OpenFiles(ifstream& inFile, ofstream& outFile)
// Post: Files have been opened and filesOK reflects the result
//     of the opening process
{
    string inFileName;    // User-specified input file name
    string outFileName;   // User-specified output file name
    cout << "Enter the name of the input file." << endl;
    cin  >> inFileName;
    inFile.open(inFileName.c_str());
    cout << "Enter the name of the output file." << endl;
    cin  >> outFileName;
    outFile.open(outFileName.c_str());
    outFile << "Billing for clients on file " << inFileName << endl;
    outFile << fixed;
}

//************************
void ProcessClients(ifstream& inFile, ofstream& outFile,
                     float hourlyRate)
// Pre:  Files have been opened and the hourly rate has been set
// Post: Each bill has been written and the summary values have
//       been written to the screen
{
    int totalTime = 0;
    int numberOfBills = 0;
    string name;
    getline(inFile, name);
    while (inFile)
    {
        outFile << name << endl;
        ProcessAClient(inFile, outFile, totalTime, hourlyRate);
        numberOfBills++;
        getline(inFile, name);
    }
    // Print summary information
    PrintResults(numberOfBills, totalTime, hourlyRate);
}

//************************
void PrintResults(int numberOfBills, int totalMinutes,
                  float hourlyRate)
// Pre:  number of bills and total minutes have been calculated
// Post: total billing and average time and bill have been printed
{
    float minutes = static_cast<float>(totalMinutes);
    cout << "Total amount billed this month is "
         << minutes / 60.0 * hourlyRate << endl;
    cout << "Average time worked per job is "
         << minutes / float(numberOfBills) / 60.0 << endl;
    cout << "Average customer bill is "
         << minutes / 60.0 * hourlyRate / float(numberOfBills) << endl;
}

//**********************************************************************
void GetAndPrintAddress(ifstream& inFile, ofstream& outFile)
// Pre: files have been opened and name has been read
// Post: address has been read from inFile and
//       written on outFile
{
    string line;
    getline(inFile, line);        // Process street line
    outFile << line << endl;
    getline(inFile, line);        // Process city line
    outFile << line << endl << endl;
}

//**********************************************************************
void ProcessAClient(ifstream& inFile, ofstream& outFile,
                    int& totalTime, float hourlyRate)
// Pre: Files have been opened, totalTime is total minutes
//      billed so far, and hourlyRate has been set
// Post: Bill has been written on outFile
{
    int time = 0;
    int hours;
    int minutes;
    float cost;
    int numberOfJobs;
    // Process
    GetAndPrintAddress(inFile, outFile);
    inFile >> numberOfJobs;
    outFile << "Number of jobs: " << numberOfJobs << endl;
    for (int count = 1; count <= numberOfJobs; count++)
    {
        inFile >> hours >> minutes;
        time = hours * 60 + minutes + time;
        outFile << "Job " << count << ": " << hours << " hours and "
                << minutes << " minutes " << endl;
    }
    cost = static_cast<float>(time) / 60.0 * hourlyRate;
    totalTime = totalTime + time;
    outFile << "Amount of bill: $" << setprecision(2) << cost
            << endl << endl;
    string skip;
    getline(inFile, skip);
}
```

TESTING: Devising a test plan for this program brings up an interesting question: Whose responsibility is it to check for errors in the input file? That is, should the application program include tests to confirm that the input file is correctly formatted or should a correctly formatted file be a precondition for the program? In this case, we included no tests for formatting because the billing program is given the task to process a file with a certain format. If we had decided to include some checks, how would the program recognize errors? For example, how would the application recognize that an address contains only one line? It might check that the second line of the address contains both numbers and letters—but what if the name line is missing? And if the program did check for correct formatting, what should it do in the case of errors? When checking the formatting of the input becomes more complicated than the required calculations, make the correct format a precondition.

Given that the program assumes correct input, which cases do we need to check for during testing? In testing the LawnCare application we need to have customers who have no jobs, one job, and more than one job. We also need runs with no customers, one customer, and more than one customer.

The following input file contains multiple customers with varying numbers of jobs. You are asked to test the program with no customers and one customer in the Case Study Follow-Up exercises.

## Input File LawnCare.txt

![](img/bd41361c8cd4e736eeb035c1237fbe0f_523_0.png)

Output File Lawn.out
