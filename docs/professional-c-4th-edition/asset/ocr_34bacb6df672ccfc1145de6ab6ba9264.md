```
if (lit == cend(allNames)) {
    break;
}
duplicates.insert(*lit);
return duplicates;
}
```

In this implementation, allNames is of type vector<string>. That way, this example can show you how to use the sort() and adjacent_find() algorithms.

Another solution is to change the type of allNames to set<string>, which results in a more compact implementation, because a set doesn't allow duplicates. This new solution loops over all vectors and tries to insert each name into allNames. When this insert fails, it means that there is already an element with that name in allNames, so the name is added to duplicates. Note that this code uses C++17 structured bindings.

```
set<string> getDuplicates(const VotersMap& votersByDistrict)
{
    set<string> allNames;
    set<string> duplicates;
    for (auto& [district, voters] : votersByDistrict) {
        for (auto& name : voters) {
            if (!allNames.insert(name).second) {
                duplicates.insert(name);
            }
        }
    }
    return duplicates;
}
```

# Testing the auditVoterRolls Function

That's the complete implementation of the voter roll audit functionality. Here is a small test program:

```
// Initialize map using uniform initialization
VotersMap voters = {
    {"Orange", {"Amy Andryck", "Bob Buffalo",
                "Charles Cat", "Dwayne Dog"}},
    {"Los Angeles", {"Elizabeth Elephant", "Fred Flamingo",
                     "Amy Aardvark"}},
    {"San Diego", {"George Goose", "Heidi Hen", "Fred Flamingo"}}
};
vector<string> felons = {"Bob Buffalo", "Charles Cat"};
// Local lambda expression to print a district
auto printDistrict = [](auto& districtPair) {
    cout << district.first << ",";
    for (auto& str : district.second) {
        cout << " (" << str << ")";
    }
    cout << endl;
};
```