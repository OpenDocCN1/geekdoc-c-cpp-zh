# Problem-Solving Case Study

```
#include <iostream>
#include <iomanip> // For setw()
#include <fstream> // For file I/O
#include <string> // For string type

using namespace std;

const int NUM_LEVELS = 4;
const int NUM_ROCK_GROUPS = 4;
typedef int VoteArray[NUM_LEVELS][NUM_ROCK_GROUPS];

void GetNames(string names[]);
// Rock group names have been prompted for and read
void OpenFiles(ifstream& voteFile, ofstream& reportFile);
// File names have been prompted for and read
void WritePerRockGroup(const VoteArray votes,
const string name[], ofstream& reportFile);
// The name of each rock group followed by the number of
// votes the group received have been written on reportFile
void WritePerLevel(const VoteArray votes, ofstream& reportFile);
// The level and the total number of votes cast by the level
// have been written on reportFile
void WriteReport(const VoteArray votes, const string name[],
ofstream& reportFile);
// The array of votes has been written in tabular form on
reportFile
void ZeroVotes(VoteArray votes);
// The array of votes has been set to all zeros

int main()
{
string name[NUM_ROCK_GROUPS]; // Array of rockGroup names
VoteArray votes; // Totals for level vs. rockGroups
int rockGroup; // Group number from votefile
int level; // Level number input from voteFile
ifstream voteFile; // Input file of level, rockGroups
ofstream reportFile; // Output file receiving summaries

OpenFiles(voteFile, reportFile);
if (!voteFile || !reportFile)
{
cout << "Files did not open successfully." << endl;
return 1;
}

GetNames(name);
ZeroVotes(votes);

// Read and tally votes
voteFile >> level >> rockGroup;
while (voteFile)
```