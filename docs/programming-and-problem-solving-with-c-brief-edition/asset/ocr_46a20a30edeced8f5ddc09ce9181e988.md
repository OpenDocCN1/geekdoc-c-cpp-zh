# Problem-Solving Case Study

```
cout << "Average time worked per job is "
<< minutes / float(numberOfBills) / 60.0 << endl;
cout << "Average customer bill is "
<< minutes / 60.0 * hourlyRate / float(numberOfBills) << endl;
}
```

```
//////////////////////////////////////////////
void GetAndPrintAddress(ifstream& inFile, ofstream& outFile)
// Pre: files have been opened and name has been read
// Post: address has been read from inFile and
// written on outFile
{
string line;
getline(inFile, line); // Process street line
outFile << line << endl;
getline(inFile, line); // Process city line
outFile << line << endl << endl;
}
```

```
//////////////////////////////////////////////
void ProcessAClient(ifstream& inFile, ofstream& outFile,
int& totalTime, float hourlyRate)
// Pre: Files have been opened, totalTime is total minutes
// billed so far, and hourlyRate has been set
// Post: Bill has been written on outfile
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
time = hours * 60 + minutes;
outFile << "Job " << count << ": " << hours
<< " hours and "
<< minutes << " minutes " << endl;
}
cost = static_cast<float>(time) / 60.0 * hourlyRate;
totalTime = totalTime + time;
outFile << "Amount of bill: $ " << setprecision(2) << cost
<< endl << endl;
string skip;
getline(inFile, skip);
}
```