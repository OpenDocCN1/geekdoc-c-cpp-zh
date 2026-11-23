duplicate registrations must have all their registrations removed, and therefore become ineligible to vote. For simplicity, assume that the list of voters is simply a list of string names. A real application would obviously require more data, such as address and party affiliation.

# The auditVoterRolls Function

The auditVoterRolls() function works in three steps:

+   1. Find all the duplicate names in all the registration lists by making a call to getDuplicates().
+   2. Combine the set of duplicates and the list of convicted felons.
+   3. Remove from every voter list all the names found in the combined set of duplicates and convicted felons. The approach taken here is to use for_each() to process each list in the map, applying a lambda expression to remove the offending names from each list.

The following typedefs are used in the code:

```
typedef map<string, list<string>> VotersMap;
typedef pair<const string, list<string>> DistrictPair;
```

Here's the implementation of auditVoterRolls():

```
// Expects a map of string/list<string> pairs keyed on district names
// and containing lists of all the registered voters in those districts.
// Removes from each list any name on the convictedFelons list and
// any name that is found on any other list.
void auditVoterRolls(VotersMap& votersByDistrict,
                     const list<string>& convictedFelons)
{
    // get all the duplicate names
    set<string> toRemove = getDuplicates(votersByDistrict);

    // combine the duplicates and convicted felons -- we want
    // to remove names on both lists from all voter rolls
    toRemove.insert(convictedFelons.cbegin(), convictedFelons.cend());

    // Now remove all the names we need to remove using
    // nested lambda expressions, the remove-erase idiom
    for_each(votersByDistrict.begin(), votersByDistrict.end(),
    [&toRemove](DistrictPair& district)
    {
        auto it = remove_if(district.second.begin(),
                            district.second.end(),
                            [&toRemove](const string& name) {
                                return (toRemove.count(name) > 0);
                            });
        district.second.erase(it, district.second.end());
    });
}
```