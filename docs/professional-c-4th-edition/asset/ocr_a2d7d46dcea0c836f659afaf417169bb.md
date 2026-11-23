# The Voter Registration Audit Problem Statement

The voter registration audit function should audit the voters' information. Assume that voter registrations are stored by district in a map that maps district names to a vector of voters. Your audit function should take this map and a vector of convicted felons as parameters, and should remove all convicted felons from the vector of voters. Additionally, the function should find all voters who are registered in more than one district and should remove those names from all districts. Voters with duplicate registrations must have all their registrations removed, and therefore become ineligible to vote. For simplicity, assume that the vector of voters is simply a vector of string names. A real application would obviously require more data, such as address and party affiliation.

# The auditVoterRolls Function

The auditVoterRolls() function works in three steps:

+   1. Find all the duplicate names in all the registration vectors by making a call to getDuplicates().
+   
+   2. Combine the set of duplicates and the vector of convicted felons.
+   
+   3. Remove from every voter vector all the names found in the combined set of duplicates and convicted felons. The approach taken here is to use for_each() to process each vector in the map, applying a lambda expression here to remove the offending names from each vector.

The following type aliases are used in the code:

```
using VotersMap = map<string, vector<string>>;
using DistrictPair = pair<const string, vector<string>>;
```

Here's the implementation of auditVoterRolls():

```
// Expects a map of string/vector<string> pairs keyed on district names
// and containing vectors of all the registered voters in those districts.
// Removes from each vector any name on the convictedFelons vector and
// any name that is found on any other vector.
void auditVoterRolls(VotersMap votersByDistrict,
       const vector<string>& convictedFelons)
{
  // Get all the duplicate names.
  set<string> toRemove = getDuplicates(votersByDistrict);
  // Combine the duplicates and convicted felons -- we want
  // to remove names on both vectors from all voter rolls.
  toRemove.insert(cbegin(convictedFelons), cend(convictedFelons));
  // Now remove all the names we need to remove using
  // nested lambda expressions and the remove-erase idiom.
  for_each(begin(votersByDistrict), end(votersByDistrict),
         [toRemove](DistrictPair& district) {
           auto it = remove_if(begin(district.second),
                             end(district.second), [&toRemove](const string& name) {
```