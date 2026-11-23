# The getDuplicates Function

The getDuplicates() function must find any name that is on more than one voter registration list. There are several different approaches one could use to solve this problem. To demonstrate the adjacent_find() algorithm, this implementation combines the lists from each district into one big list and sorts it. At that point, any duplicate names between the different lists will be next to each other in the big list. Now getDuplicates() can use the adjacent_find() algorithm on the big, sorted, list to find all consecutive duplicates and store them in a set called duplicates. Here is the implementation:

![](bbox=[0.1, 0.28, 0.15, 0.34])

```
```cpp
// getDuplicates()
// Returns a set of all names that appear in more than one list in
// the map.
set<string> getDuplicates(const VotersMap& votersByDistrict)
{
    // Collect all the names from all the lists into one big list
    list<string> allNames;
    for (auto& district : votersByDistrict) {
        allNames.insert(allNames.end(), district.second.begin(),
                        district.second.end());
    }

    // sort the list - use the list version, not the general algorithm,
    // because the list version is faster
    allNames.sort();

    // Now it's sorted, all duplicate names will be next to each other.
    // Use adjacent_find() to find instances of two or more identical names
    // next to each other.
    // Loop until adjacent_find() returns the end iterator.
    set<string> duplicates;
    for (auto lit = allNames.cbegin(); lit != allNames.cend(); ++lit) {
        lit = adjacent_find(lit, allNames.cend());
        if (lit == allNames.cend()) {
            break;
        }
        duplicates.insert(*lit);
    }
    return duplicates;
}
```
```

Code snippet from AuditorRolls\AuditVoterRolls.cpp

In this implementation, allNames is of type list<string>. That way, this example can show you how to use the sort() and adjacent_find() algorithms. Another solution is to change the type of allNames to set<string>, which results in a more compact implementation, because a set doesn't allow duplicates. This new solution loops over all lists and tries to insert each name into allNames.