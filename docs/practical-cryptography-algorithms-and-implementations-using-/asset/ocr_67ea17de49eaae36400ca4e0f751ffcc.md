```
int index = 0;
// Finding the specific position for each of the
character
for (vector <Rotor_Pair> :: iterator it = first_rotor.
begin(); it != first_rotor.end(); it++) {
if ((*it).second == pos) break;
else index++;
}
// Rotating the first rotor
Rotor_Pairtrp = first_rotor.front();
first_rotor.erase(first_rotor.begin());
first_rotor.push_back(trp);
pos = (second_rotor[index]).first;
index = 0;
// Finding the specific position for each of the
character
for (vector <Rotor_Pair> :: iterator it = second_
rotor.begin(); it != second_rotor.end(); it++) {
if ((*it).second == pos) break;
else index++;
}
// Rotating the second rotor
if (count% 26 == 0) {
Rotor_Pairtrp = second_rotor.front();
second_rotor.erase(second_rotor.begin());
second_rotor.push_back(trp);
}
pos = (third_rotor[index]).first;
index = 0;
// Finding the specific position for each of the
character
for (vector <Rotor_Pair> :: iterator it = third_rotor.
begin(); it ! = second_rotor.end(); it++) {
if ((*it).second == pos) break;
else index++;
}
// Rotating the third rotor
if (count% 676 == 0) {
Rotor_Pairtrp = third_rotor.front();
third_rotor.erase(third_rotor.begin());
third_rotor.push_back(trp);
}
ch = pos - 1 + 65; //Converting Decimal to ASCII
return tolower(ch);
}
```