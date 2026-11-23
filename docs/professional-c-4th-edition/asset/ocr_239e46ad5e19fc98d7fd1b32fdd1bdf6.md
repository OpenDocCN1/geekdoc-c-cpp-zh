```
cout << "readFile(): counting number of citations" << endl;
while ((inputFile.eof()) {
    // Skip white space before the next entry.
    inputFile >> ws;
    string temp;
    getline(inputFile, temp);
    if (!inputFile.empty()) {
        cout << "Citation " << count << ": " << temp << endl;
        count++;
    }
}
```

```
cout << "Found " << count << " citations" << endl;
cout << "readFile(): reading citations" << endl;
if (count == 0) {
    // Allocate an array of strings to store the citations.
    mCitations = new string[count];
    mNumCitations = count;
    // Seek back to the start of the citations.
    inputFile.seekg(citationsStart);
    // Read each citation and store it in the new array.
    for (int count = 0; count < mNumCitations; count++) {
        string temp;
        getline(inputFile, temp);
        if (!temp.empty()) {
            cout << temp << endl;
            mCitations[count] = temp;
        }
    } else {
        mNumCitations = -1;
    }
}
cout << "readFile(): finished" << endl;
```

Running the same test with this program gives the following output:

```
Enter a file name ("STOP" to stop): paper1.txt
readFile(): counting number of citations
Citation 0: Gödel, "Über formal unentscheidbare Sätze der Principia Mathematica und
verwandter Systeme I", Monatshefte für Math. Phys., 38 (1931), 173-198.
Citation 1: Alonzo Church, "An unsolvable problem of elementary number theory",
American J. of Math., 58 (1936), 345-363.
Citation 2: Alonzo Church, "A note on the Entscheidungsproblem", J. of Symbolic
Logic, 1 (1936), 40-41.
Citation 3: E.W. Hobson, "Theory of functions of a real variable (2nd ed., 1921)",
78-84
Found 4 citations
readFile(): reading citations
readFile(): finished
Alan Turing, "On Computable Numbers, with an Application to the
Entscheidungsproblem", Proceedings of the London Mathematical Society, Series 2,
Vol.42 (1936-37), 230-265.
[ 4 empty lines omitted for brevity ]
Enter a file name ("STOP" to stop): STOP
```