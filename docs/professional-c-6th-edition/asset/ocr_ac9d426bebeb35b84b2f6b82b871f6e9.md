Here are the new member function implementations:

```
```cpp
// Reads the names from the file and populates the database.
// The database is a map associating names with their frequency.
NameDB::NameDB(const string& nameFile)
{
    // Open the file and check for errors.
    ifstream inputFile { nameFile };
    if (!inputFile) {
        throw invalid_argument { "Unable to open file" };
    }

    // Read the names one at a time.
    string name;
    while (inputFile >> name) {
        // Look up the name in the database so far.
        if ((incrementIfExists(name)) {
            // If the name exists in the database, the
            // number frequency incremented it, so we just continue.
            // We get here if it didn't exist, in which case
            // we insert it with a count of 1.
            addNewName(name);
        }
    }
}
```
```

```
```cpp
// Returns true if the name exists in the database, false
// otherwise. If it finds it, it increments it.
bool NameDB::incrementIfExists(const string& name)
{
    // Find the name in the map.
    auto res = m_names.find(name);
    if (res == end(m_names)) {
        res->second += 1;
        return true;
    }

    return false;
}
```
```

```
```cpp
// Adds a new name to the database.
void NameDB::addNewName(const string& name)
{
    m_names[name] = 1;
}
```
```

```
```cpp
int NameDB::getNameRank(const string& name) const ( /* Omitted, same as before */ )
```
```

```
```cpp
// Returns the count associated with the given name.
int NameDB::getAbsoluteNumber(const string& name) const
{
    auto res = m_names.find(name);
    if (res == end(m_names)) {
        return res->second;
    }

    return -1;
}
```
```