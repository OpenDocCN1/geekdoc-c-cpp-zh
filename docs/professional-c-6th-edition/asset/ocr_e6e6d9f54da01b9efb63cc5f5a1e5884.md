```
public:
// Reads list of baby names in namefile to populate the database.
// Throws invalid_argument if namefile cannot be opened or read.
explicit NameDB(const std::string& namefile);
// Returns the rank of the name (1st, 2nd, etc).
// Returns -1 if the name is not found.
int getNameRank(const std::string& name) const;
// Returns the number of babies with a given name.
// Returns -1 if the name is not found.
int getAbsoluteNumber(const std::string& name) const;

}; // Private members not shown yet ...
```

The hard part is choosing a good data structure for the in-memory database. A first attempt is a vector of name/count pairs. Remember, pair is a utility class that combines two values of possibly different types. Each entry in the vector stores one of the names, along with a count of the number of times that name shows up in the raw data file. Here is the complete class definition with this design:

```
export class NameDB
{
public:
    explicit NameDB(const std::string& namefile);
    int getNameRank(const std::string& name) const;
    int getAbsoluteNumber(const std::string& name) const;

private:
    std::vector<std::pair<std::string, int>> m_names;

    // Helper member functions
    bool nameExists(const std::string& name) const;
    void incrementNameCount(const std::string& name);
    void addNewName(const std::string& name);
};
```

Here are the implementations of the constructor and the helper member functions nameExists(), incrementNameCount(), and addNewName(). The loops in nameExists() and incrementNameCount() iterate over all the elements of the vector.

```
// Reads the names from the file and populates the database.
// The database is a vector of name/count pairs, storing the
// number of times each name shows up in the raw data.
NameDB::NameDB(const std::string& namefile)
{
    // Open the file and check for errors.
    ifstream inputFile { namefile };
    if (!inputFile) {
        throw invalid_argument { "Unable to open file" };
    }

    // Read the names one at a time.
    string name;
    while (inputFile >> name) {
        // Look up the name in the database so far.
        if (nameExists(name)) {
```