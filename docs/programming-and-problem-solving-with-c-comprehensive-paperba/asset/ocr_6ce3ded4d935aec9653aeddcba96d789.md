```
{
   votes[level-1][rockGroup-1]++;
   voteFile >> level >> rockGroup;
}
WriteReport(votes, name, reportFile);
WritePerRockGroup(votes, name, reportFile);
WritePerLevel(votes, reportFile);
return 0;
}
```

```
//******************************************************************
void OpenFiles(ifstream& text, ofstream& outFile)
{
   string inFileName;
   string outFileName;
   cout << "Enter the name of the file to be processed"
       << endl;
   cin >> inFileName;
   text.open(inFileName.c_str());
   cout << "Enter the name of the output file" << endl;
   cin >> outFileName;
   outFile.open(outFileName.c_str());
   outFile << "Analysis of exams on file " << inFileName
       << endl << endl;
}
```

```
//******************************************************************
void GetNames(string name[])
{
   string inputStr;
   int rockGroup;
   cout << "Enter the names of the rock groups, one per line,"
       << endl << "in the order they appear on the ballot." << endl;
   getline(cin, inputStr); // Bypass eoln
   for (rockGroup = 0; rockGroup < NUM_ROCK_GROUPS; rockGroup++)
   {
      getline(cin, inputStr);
      name[rockGroup] = inputStr.substr(0,16);
   }
}
```

```
//******************************************************************
void ZeroVotes(VoteArray votes)
{
   int level;
   int rockGroup;
```