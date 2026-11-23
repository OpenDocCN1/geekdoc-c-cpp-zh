```
```cpp
ifstream inFile(nameFile.c_str());
if (!inFile) {
    throw invalid_argument("Unable to open file");
}

// Read the names one at a time.
string name;
while (inFile >> name) {
    // Look up the name in the database so far.
    if (nameExists(name)) {
        // If the name exists in the database, just increment the
        // incrementNameCount(name);
    } else {
        // If the name doesn't yet exist, add it with a count of 1.
        addNewName(name);
    }
}
inFile.close();
}

// Returns true if the name exists in the database, false otherwise.
bool NameDB::nameExists(const string& name) const
{
    // Iterate through the vector of names looking for the name.
    for (auto it = mNames.cbegin(); it != mNames.cend(); ++it) {
        if (it->first == name) {
            return true;
        }
    }
    return false;
}

// Precondition: name exists in the vector of names.
// Postcondition: the count associated with name is incremented.
void NameDB::incrementNameCount(const string& name)
{
    for (auto it = mNames.begin(); it != mNames.end(); ++it) {
        if (it->first == name) {
            it->second++;
            return;
        }
    }
}

// Adds a new name to the database
void NameDB::addNewName(const string& name)
{
    mNames.push_back(make_pair(name, 1));
}
```
```

Code snippet from NameDB/FirstAttempt/NameDB.cpp

Note that in the preceding example, you could use an algorithm like `find_if()` to accomplish the same thing as the loops in `nameExists()` and `incrementNameCount()`. We show the loops explicitly in order to emphasize the performance problems.