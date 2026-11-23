# Second Design Attempt

With these two observations from the gprof output, it's time to redesign the program. The new design uses a map instead of a vector. Chapter 17 explains that the Standard Library map keeps the entries sorted, and provides O(log n) lookup instead of the O(n) searches in a vector. A good exercise for you to try would be to use an std::unordered_map, which has an expected O(1) for look-ups, and to use a profiler to see if that is faster than std::map for this application.

The new version of the program also combines nameExists() and incrementNameCount() into one nameExistsAndIncrement() method.

Here is the new class definition:

```
#include <string_view>
#include <string>
#include <map>

class NameDB
{
public:
    NameDB(std::string_view nameFile);
    int getNameRank(std::string_view name) const;
    int getNameNumber(std::string_view name) const;

private:
    std::map<std::string, int> mNames;
    bool nameExistsAndIncrement(std::string_view name);
    void addNewName(std::string_view name);
};
```

Here are the new method implementations:

```
// Read the names from the file and populates the database.
// The database is a map associating names with their frequency.
NameDB::NameDB(std::string_view nameFile)
{
    // Open the file and check for errors.
    ifstream inputFile(nameFile.data()));
    if (!inputFile) {
        throw invalid_argument("Unable to open file");
    }

    // Read the names one at a time.
    string name;
    while (inputFile >> name) {
        // Look up the name in the database so far.
        if (nameExistsAndIncrement(name)) {
            // If the name exists in the database, the
            // method incremented it, so we just continue.
            // We get here if it didn't exist, in which case
            // we add it with a count of 1.
            addNewName(name);
        }
    }
}
```