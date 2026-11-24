```
using namespace std;

struct GradeStatistics
{
   int numGrades;        // Number of grades
   float average;        // Average grade
   int highest;          // Highest grade
   int lowest;           // Lowest grade
   int aboveAverage;     // Number of grades above the average
   int belowAverage;     // Number of grades below the average
   int grades[ 101 ];    // Array of grades
};

// Declare function prototypes
void CalculateStatistics( GradeStatistics& statistics,
   ifstream& inData );

// Post: Data has been read and statistics calculated
void OpenFiles( ifstream& inData, ofstream& outData );

// Post: File names have been prompted for and files are opened
void InputFileName( ... );

// Pre: Input file name has been written on output file
void ProcessGrades( GradeStatistics& statistics, ifstream& inData );

// Post: Grades are assigned and read from inData.
// Post: numGrades is the number of grades in inData
void CalculateAverage( GradeStatistics& statistics );

// Post: Average grade has been calculated
void CalculateHighest( GradeStatistics& statistics );

// Post: Highest grade has been calculated
void CalculateLowest( GradeStatistics& statistics );

// Post: Return value is the lowest grade
void CalculateAboveAverage( GradeStatistics& statistics );

// Post: Number of grades above the average has been calculated
void CalculateBelowAverage( GradeStatistics& statistics );

// Post: Number of grades below the average has been calculated
void PrintResults( GradeStatistics statistics, ofstream& outData );

// Pre: outData has been opened
// Post: Output has been written on outData

int main()
{
   GradeStatistics statistics;

   // Declare and open files
   ifstream inData;
   ofstream outData;
   OpenFiles( inData, outData );

   if ( !inData || !outData )
   {
      cout << "Files not opened successfully." << endl;
      return 1;
   }
}
```