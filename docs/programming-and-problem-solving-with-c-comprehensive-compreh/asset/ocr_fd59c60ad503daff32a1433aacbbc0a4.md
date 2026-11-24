```
```cpp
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
}
```
```